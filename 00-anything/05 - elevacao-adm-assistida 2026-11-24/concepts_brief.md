# Auto-Detecção de Privilégio Administrativo e Elevação Assistida (Técnico Brasfort v2)

* **Author:** Renato França
* **Date:** 2026-11-24

## Overview

Estações da frota Brasfort apresentam estados inconsistentes de UAC (`EnableLUA = 1` em parte das máquinas e `EnableLUA = 0` em outras). Em máquinas com UAC desativado (caso observado na `TI-1709` via TeamViewer), o Windows ignora `<requestedExecutionLevel level="requireAdministrator" />` no `app.manifest` e executa o `TecnicoBrasfort.exe` diretamente sob a conta padrão logada (`BRASFORT\joaozinho.teste`), causando falha imediata em operações administrativas (`sfc /scannow`, gravação em `C:\Users\Public\Desktop\TecnicoBrasfort_Logs`, `DISM`, `netsh`, `Spooler`).

Esta funcionalidade adiciona detecção automática de privilégio administrativo e do estado do UAC no startup do `TecnicoBrasfort.exe` (antes do `AccessGateDialog`), oferecendo elevação assistida com a credencial de TI do técnico (`DOMINIO\usuario` + senha, membro de `Workstation Administrators`), sem dupla autenticação após elevação e com diagnóstico claro caso a conta não pertença ao grupo local `Administrators`.

## Analysis

### 1. Comportamento Mutuamente Exclusivo do Kernel do Windows (`EnableLUA`)

* **Com `EnableLUA = 1` (UAC ativo):** Chamar `CreateProcessWithLogonW` (`ProcessStartInfo` com `UseShellExecute = false` + `UserName`/`Password`) gera um token filtrado (*Medium Integrity*) mesmo para contas administradoras e falha com **Win32 Error 740 (`ERROR_ELEVATION_REQUIRED`)** devido ao `requireAdministrator` no manifest. Nesse cenário, a elevação deve usar `UseShellExecute = true` + `Verb = "runas"`.
* **Com `EnableLUA = 0` (UAC desativado):** O Windows ignora `requireAdministrator` e `Verb = "runas"` (relançando sem pedir credenciais). Nesse cenário, `CreateProcessWithLogonW` com uma conta membro do grupo local `Administrators` gera diretamente um token administrativo completo.
* **Leitura 64-bit do Registro:** Ler `EnableLUA` e `ConsentPromptBehaviorUser` em `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` via `RegistryView.Registry64` (reaproveitando o padrão de `HostEnvironmentAdapter.OpenLocalMachineKey()`).

### 2. Risco Crítico de Segurança no Bypass do `AccessGate`

* Passar uma flag de linha de comando (como `--skip-access-gate` ou reutilizar `--elevated-attempt`) para pular o `AccessGateDialog` no processo relançado cria um **bypass trivial** via CMD ou atalho, violando a política *fail-closed* do projeto.
* Para eliminar a dupla autenticação de forma segura, o processo elevado deve validar **seu próprio token real do Windows** (`WindowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator)` e, opcionalmente, pertinência a um grupo AD confiável configurado em `config.json`, como `Workstation Administrators`), sem jamais confiar em argumentos de linha de comando.

### 3. Execução a partir da Área de Trabalho do Usuário, Unidades Mapeadas e `seclogon`

* **Área de Trabalho / OneDrive (`C:\Users\<usuario>\Desktop`):** Ao relançar sob outra conta via `CreateProcessWithLogonW`, definir `WorkingDirectory = Environment.SystemDirectory` evita falhas de ACL no diretório de trabalho (o `Program.cs` já carrega `config.json` por `AppDomain.CurrentDomain.BaseDirectory`). Se a conta de TI não tiver leitura ao `.exe` em pastas redirecionadas/OneDrive, exibir orientação clara para copiar para `C:\Temp` ou executar da pasta de rede.
* **Unidades mapeadas (`Z:\`):** Mapeamentos de letra pertencem à sessão de logon original e desaparecem ao trocar de conta; resolver para caminho UNC via `WNetGetConnection` (`mpr.dll`) antes de relançar.
* **Serviço Secondary Logon (`seclogon`):** Se desativado por GPO (`Win32Exception 1058`), traduzir o erro com instrução acionável em vez de falha genérica.
* **Parsing de credenciais:** Suportar `DOMINIO\usuario`, UPN `usuario@dominio.com` (com `Domain = ""`), `.\Administrador` (`Domain = Environment.MachineName`) e `usuario` simples (assumindo `Environment.UserDomainName`).
* **Auditoria preservada:** `EnvironmentContext.ResolveInteractiveUser()` consulta o dono de `explorer.exe` no mesmo `SessionId`, mantendo o registro correto de `ElevatedAdmin` (técnico) e `InteractiveUser` (usuário final) nos logs do `AuditLogger`.

### 4. Compatibilidade com C# 5.0 e Testes Headless

* Toda a lógica de decisão (`AlreadyElevated`, `RelaunchRunAs`, `PromptCredentials`, `BlockLoop`), parsing de credenciais e política de bypass deve viver em `src/TecnicoBrasfort/Core/` atrás de interfaces testáveis (100% headless no `TecnicoBrasfort.Tests.exe`), ficando em `UI/` apenas o diálogo `ElevationCredentialDialog` em WinForms puro sem `.resx`.
* Não adicionar `System.DirectoryServices.AccountManagement` (evita dependência extra e chamadas LDAP bloqueantes); usar `System.Security.Principal` e P/Invoke mínimo (`advapi32.dll` / `mpr.dll`).

## Goals vs. Non-Goals

* **In-Scope Goals:**
  * Detectar no startup (antes do `ConfigLoader`/`AccessGateDialog`) se o processo atual possui `WindowsBuiltInRole.Administrator` e qual o valor de `EnableLUA` / `ConsentPromptBehaviorUser`.
  * Relançar com trava contra loop (`--elevated-attempt`) usando `Verb = "runas"` quando `EnableLUA = 1` e prompt de credencial de TI (`ElevationCredentialDialog`) quando `EnableLUA = 0`.
  * Pré-validar credencial e pertinência ao grupo local `Administrators` (`LogonUserW`) no fluxo `EnableLUA = 0`, exibindo diagnóstico inline (senha incorreta vs. conta não é Admin local / falta GPO `Workstation Administrators`).
  * Eliminar dupla autenticação após elevação validando o **token real do Windows** + política no `config.json` (nunca flag CLI).
  * Resolver letras de rede mapeadas para UNC e usar `WorkingDirectory = Environment.SystemDirectory` no relançamento.
* **Out-of-Scope Non-Goals:**
  * Embutir ou persistir credenciais administrativas no executável ou em `config.json`.
  * Contornar UAC Secure Desktop no TeamViewer sem serviço instalado.
  * Alterar GPOs ou adicionar contas ao grupo local `Administrators` automaticamente sem privilégio prévio.

## Alternatives Weighed

* **Flag CLI (`--skip-access-gate`) para evitar dupla autenticação:** Rejeitada pela análise técnica — facilmente forjável por qualquer usuário/atalho, quebrando a política *fail-closed*.
* **Manter `AccessGateDialog` sempre obrigatório mesmo após elevação:** Alternativa de defesa em profundidade máxima, porém rejeitada pelo autor pela fricção de dupla autenticação em atendimentos; substituída por bypass baseado no token elevado + grupo AD/política em `config.json`.
* **Alterar `app.manifest` de `requireAdministrator` para `asInvoker`:** Rejeitada — forçaria 2 processos em 100% das máquinas e removeria o escudo UAC nativo nas máquinas com `EnableLUA = 1`.
* **Spawnar direto sem pré-validação `LogonUserW`:** Alternativa mais simples, porém com UX inferior (fecha o app e abre um segundo processo apenas para reportar erro de senha ou falta de permissão).

## Key Decisions & Staging for Next Steps

Decisões consolidadas para o `/egm-draft`:

1. **Política de bypass do `AccessGateDialog` (telinha de senha do próprio app):** Quando `SkipAccessGateWhenElevated: true` em um `config.json` íntegro, qualquer processo cujo token real do Windows possua `WindowsBuiltInRole.Administrator` acessa o painel diretamente sem pedir a senha do app — eliminando dupla autenticação tanto no fluxo `EnableLUA = 1` (UAC nativo) quanto no fluxo `EnableLUA = 0` (prompt de credencial de TI). Nunca usar flag de linha de comando para pular autenticação; se `config.json` estiver ausente ou corrompido, manter bloqueio *fail-closed*.
2. **Manifesto e `ConsentPromptBehaviorUser`:** Manter `requireAdministrator` no `app.manifest`. Ler `EnableLUA` e `ConsentPromptBehaviorUser` via `RegistryView.Registry64`; caso `EnableLUA = 1` com `ConsentPromptBehaviorUser = 0` impeça `runas`, exibir diagnóstico claro.
3. **Domínio padrão e grupo AD:** Pré-preencher o campo de usuário no `ElevationCredentialDialog` com `Environment.UserDomainName + "\\"` (ex.: `BRASFORT\`), com suporte a `DOMINIO\usuario`, UPN `usuario@dominio`, `.\local` e `usuario` simples. O diagnóstico de falha de privilégio deve citar explicitamente o grupo `BRASFORT\Workstation Administrators` / `Administrators` local.
4. **Pré-validação via `LogonUserW` + rede de segurança `--elevated-attempt`:** Pré-validar credencial e `WindowsBuiltInRole.Administrator` inline antes de relançar; usar `WorkingDirectory = Environment.SystemDirectory` e resolver unidades mapeadas (`WNetGetConnection`) para UNC.
