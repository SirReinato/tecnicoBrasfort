# Auto-Detecção de Privilégio Administrativo e Elevação Assistida (Técnico Brasfort v2.1)

*   **Author:** Renato França
*   **Status:** Draft
*   **Date:** 2026-11-24

--------------------------------------------------------------------------------

## Overview

Estações da frota Brasfort possuem configurações inconsistentes de Controle de Conta de Usuário (UAC): parte opera com UAC ativo (`EnableLUA = 1`) e parte com UAC desativado (`EnableLUA = 0`). Quando o técnico executa o `TecnicoBrasfort.exe` em uma estação com `EnableLUA = 0` logada com usuário padrão (como `BRASFORT\joaozinho.teste` na `TI-1709` via TeamViewer), o Windows ignora o manifesto `requireAdministrator` e abre o aplicativo sem privilégio administrativo. Como consequência, operações essenciais como `sfc /scannow`, `DISM`, `netsh`, reinício do `Spooler` e gravação de log secundário em `C:\Users\Public\Desktop\TecnicoBrasfort_Logs` falham por falta de permissão.

Esta atualização adiciona detecção automática de privilégio administrativo e do estado do UAC na inicialização (antes do `ConfigLoader` e do `AccessGateDialog`), conduzindo o técnico para a elevação assistida com sua própria credencial de TI (`DOMINIO\usuario` + senha, membro de `BRASFORT\Workstation Administrators`), eliminando a dupla autenticação após o processo estar autenticamente elevado e oferecendo diagnósticos claros em caso de falha.

## The Problem

1. **Falha silenciosa do `requireAdministrator` quando `EnableLUA = 0`:** Embora o `app.manifest` já declare `<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />`, o Windows só solicita elevação UAC quando `EnableLUA = 1`. Em máquinas com `EnableLUA = 0`, o executável abre diretamente no token padrão do usuário logado.
2. **Incompatibilidade mútua no kernel do Windows ao relançar:**
   * Quando `EnableLUA = 0`, relançar o processo com `UseShellExecute = true` e `Verb = "runas"` não abre prompt de credenciais — o processo apenas reabre sem privilégios (gerando risco de loop infinito se não houver trava).
   * Quando `EnableLUA = 1`, iniciar outro processo com usuário/senha (`CreateProcessWithLogonW` / `ProcessStartInfo` com `UserName` e `Password`) gera um token filtrado (*Medium Integrity*) mesmo para administradores e falha imediatamente com Win32 Error `740 (ERROR_ELEVATION_REQUIRED)`.
3. **Atrito de dupla autenticação e risco de bypass inseguro:** Exigir a senha do painel (`AccessGateDialog`) depois que o técnico já autenticou sua conta administrativa de TI gera fricção em todo atendimento remoto. Porém, pular o `AccessGateDialog` via argumento de linha de comando (ex.: `--skip-access-gate`) criaria um bypass trivial via CMD ou atalho, quebrando a política *fail-closed* do aplicativo.
4. **Restrições de execução na Área de Trabalho e unidades mapeadas:** Quando o executável é copiado para a Área de Trabalho do usuário padrão (`C:\Users\<usuario>\Desktop`) ou aberto via letra de rede mapeada (`Z:\`), a troca de conta no relançamento pode falhar por perda de mapeamento de sessão, ACL de pastas redirecionadas/OneDrive ou erro de `WorkingDirectory`.

## Goals

*   **Detecção no Startup:** Verificar no início do `Program.cs` (antes de `ConfigLoader` e `AccessGateDialog`) se o token atual pertence ao grupo `BUILTIN\Administrators` (`WindowsBuiltInRole.Administrator`) e ler `EnableLUA` e `ConsentPromptBehaviorUser` em `RegistryView.Registry64`.
*   **Relançamento Seguro por Cenário de UAC:**
    *   Quando `EnableLUA = 1` e o processo não estiver elevado: relançar via `UseShellExecute = true` + `Verb = "runas"` com trava `--elevated-attempt`.
    *   Quando `EnableLUA = 0` e o processo não estiver elevado: abrir `ElevationCredentialDialog` (pré-preenchido com `Environment.UserDomainName + "\\"`), pré-validar credencial e pertinência a `Administrators` via `LogonUserW` e relançar com `ProcessStartInfo` + trava `--elevated-attempt`.
*   **Diagnóstico Acionável:** Distinguir claramente senha incorreta, conta válida que não é Admin local (citando `BRASFORT\Workstation Administrators` / GPO), serviço `seclogon` desativado (`1058`), bloqueio `ConsentPromptBehaviorUser = 0` e erro de acesso ao `.exe` em Desktop/OneDrive.
*   **Eliminação Segura da Dupla Autenticação:** Quando `SkipAccessGateWhenElevated: true` em um `config.json` íntegro e o token real do Windows possuir `WindowsBuiltInRole.Administrator`, liberar acesso direto ao `MainForm` sem exibir o `AccessGateDialog` (nunca confiar em argumentos de linha de comando; manter *fail-closed* se `config.json` faltar ou estiver corrompido).
*   **Resiliência de Caminhos e Auditoria:** Resolver letras de rede mapeadas para UNC (`WNetGetConnection`), usar `WorkingDirectory = Environment.SystemDirectory` no relançamento e preservar a identificação correta de `ElevatedAdmin` (técnico) vs `InteractiveUser` (usuário final) no `AuditLogger`.
*   **Conformidade de Engenharia:** Código 100% compatível com C# 5.0 estrito (`/warnaserror+`), zero `.resx`, zero NuGet e suíte de decisão/parsing 100% testável headless no `TecnicoBrasfort.Tests.exe`.

## Non-Goals

*   Embutir ou salvar senhas administrativas de TI no código-fonte, no executável ou no `config.json`.
*   Contornar o UAC Secure Desktop em sessões do TeamViewer sem serviço instalado.
*   Alterar GPOs do Active Directory ou adicionar contas ao grupo local `Administrators` automaticamente sem privilégio prévio.
*   Utilizar `System.DirectoryServices.AccountManagement` ou consultas LDAP bloqueantes no startup.

## Critical User Journeys (CUJs)

### CUJ 1: Atendimento em máquina com UAC desativado (`EnableLUA = 0`) a partir da Área de Trabalho do usuário padrão

*   **Given**: Estação `TI-1709` com `EnableLUA = 0`, usuário comum `BRASFORT\joaozinho.teste` logado, e `TecnicoBrasfort.exe` + `config.json` (`SkipAccessGateWhenElevated: true`) na Área de Trabalho do usuário.
*   **When**: O técnico abre o `TecnicoBrasfort.exe` pelo TeamViewer.
*   **Then**: O app detecta que não possui `WindowsBuiltInRole.Administrator` e que `EnableLUA = 0`, exibe `ElevationCredentialDialog` pré-preenchido com `BRASFORT\`, pré-valida a credencial do técnico via `LogonUserW`, relança o processo elevado (com `WorkingDirectory = System32`), valida `config.json` e o token elevado, pula o `AccessGateDialog` sem pedir senha novamente e abre o `MainForm` exibindo `Admin: BRASFORT\<tecnico> | Usuario: BRASFORT\joaozinho.teste`.

### CUJ 2: Atendimento em máquina com UAC ativo (`EnableLUA = 1`)

*   **Given**: Estação com `EnableLUA = 1` e `config.json` íntegro com `SkipAccessGateWhenElevated: true`.
*   **When**: O técnico abre o `TecnicoBrasfort.exe` e informa sua credencial no prompt nativo do UAC do Windows (ou já inicia elevado).
*   **Then**: O processo nasce com token elevado (`WindowsBuiltInRole.Administrator`), valida o `config.json` e abre o `MainForm` diretamente sem exibir uma segunda tela de senha (`AccessGateDialog`). Caso chegue sem elevação (ex.: `__COMPAT_LAYER=RunAsInvoker`), relança uma única vez via `Verb = "runas"`.

### CUJ 3: Credencial inválida ou conta sem permissão administrativa local

*   **Given**: Estação com `EnableLUA = 0` e o técnico digita senha incorreta ou uma conta que ainda não recebeu a GPO do grupo `BRASFORT\Workstation Administrators`.
*   **When**: O técnico confirma no `ElevationCredentialDialog`.
*   **Then**: A pré-validação via `LogonUserW` intercepta a falha inline sem fechar o aplicativo, informando se a senha/usuário está incorreto ou se a conta autenticou mas não pertence ao grupo local `Administrators` (orientando verificar a GPO de `Workstation Administrators`), permitindo tentar outra conta imediatamente.

### CUJ 4: Falha de integridade de `config.json` ou serviço `seclogon` desativado

*   **Given**: `config.json` ausente/corrompido na pasta do `.exe`, ou serviço `seclogon` desativado na estação com `EnableLUA = 0`.
*   **When**: O fluxo de startup ou elevação é executado.
*   **Then**: Se `config.json` estiver ausente ou inválido, o `AccessGate` mantém bloqueio *fail-closed* mesmo se elevado. Se `seclogon` estiver desativado (`1058`), o diálogo exibe diagnóstico específico em vez de erro genérico.

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

A solução divide a lógica de decisão pura (100% testável em modo headless no `Core/`) da interação Win32/Registro (`ElevationService`) e do formulário de credenciais (`UI/ElevationCredentialDialog`), mantendo `requireAdministrator` no `app.manifest` e evitando qualquer dependência externa ou alteração em `scripts/build.ps1`.

### Fluxo de Startup e Elevação (`Program.cs`)

```mermaid
flowchart TD
    START["Program.Main(args)"] --> ADM{"IsCurrentProcessAdministrator()?"}
    ADM -->|Sim| CFG["ConfigLoader.LoadWithStatus()"]
    ADM -->|Nao| LOOP{"args contem --elevated-attempt?"}
    LOOP -->|Sim| BLK["Exibe diagnostico: conta sem Admin local / GPO Workstation Administrators -> Encerra"]
    LOOP -->|Nao| UAC["ReadUacPolicy() via RegistryView.Registry64"]
    UAC -->|"EnableLUA == 1 e ConsentPromptBehaviorUser == 0"| DENY["Exibe diagnostico: UAC Auto-Deny por GPO -> Encerra"]
    UAC -->|"EnableLUA == 1"| RUNAS["RelaunchWithRunAs(--elevated-attempt, WorkingDir=System32)"]
    UAC -->|"EnableLUA == 0"| DLG["ElevationCredentialDialog (pre-preenchido com DOMAIN\\)"]
    DLG -->|"LogonUserW + IsInRole(Admin) OK"| CRED["RelaunchWithCredentials(SecureString, --elevated-attempt)"]
    CFG --> VALID{"AccessGate.IsConfigurationValid()?"}
    VALID -->|Nao| FAIL["Bloqueio Fail-Closed -> Encerra"]
    VALID -->|Sim| SKIP{"ShouldPromptForPassword(loadResult, isElevated)?"}
    SKIP -->|Sim| GATE["AccessGateDialog (senha do app)"]
    SKIP -->|Nao| MAIN["MainForm (Admin: tecnico | Usuario: final)"]
    GATE -->|OK| MAIN
```

### Mudanças nos Componentes

1. **`Core/Models.cs` (`AppConfig`)**:
   * Adicionar `[DataMember] public bool SkipAccessGateWhenElevated { get; set; }`, inicializado como **`false`** no construtor e no callback `[OnDeserializing]` para preservar comportamento conservador caso a chave seja omitida de um `config.json` antigo.
2. **`Core/AccessGate.cs`**:
   * Adicionar `public static bool ShouldPromptForPassword(ConfigLoadResult loadResult, bool isElevatedAdmin)`. Retorna `false` (pula `AccessGateDialog`) apenas quando `loadResult != null && loadResult.FileFound && loadResult.ParseSucceeded && loadResult.Config != null` e (`!loadResult.Config.RequireAccessPassword` ou (`loadResult.Config.SkipAccessGateWhenElevated && isElevatedAdmin`)).
3. **`Core/ElevationPolicy.cs`** *(Novo — Lógica Pura Headless)*:
   * Enum `ElevationDecision` (`AlreadyElevated`, `RelaunchRunAs`, `PromptCredentials`, `BlockedConsentDeny`, `BlockedLoop`).
   * DTOs `UacPolicyState` (`EnableLua`, `ConsentPromptBehaviorUser`) e `ParsedCredentials` (`Domain`, `UserName`).
   * `Evaluate(bool isElevated, UacPolicyState uac, bool isRetryAttempt)`: implementa a matriz de decisão sem tocar em Registro ou Win32.
   * `ParseCredentials(string rawUser, string defaultDomain)`: normaliza `DOMINIO\usuario`, UPN `usuario@dominio` (`Domain = ""`), `.\usuario` (`Environment.MachineName`) e `usuario` simples (`defaultDomain`).
   * `HasElevationRetryFlag(string[] args)` e `BuildRetryArguments(string[] args)`: detecta/anexa `--elevated-attempt` preservando outros argumentos.
4. **`Core/ElevationService.cs`** *(Novo — Win32 & Registro 64-bit)*:
   * `IsCurrentProcessAdministrator()`: verifica `WindowsIdentity.GetCurrent()` + `WindowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator)`.
   * `ReadUacPolicy()`: lê `EnableLUA` e `ConsentPromptBehaviorUser` em `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` com `RegistryView.Registry64` (fallback `RegistryView.Default`).
   * `ResolveExecutablePath(string exePath)`: usa P/Invoke `WNetGetConnectionW` (`mpr.dll`) para converter letras de rede mapeadas (`Z:\...`) em caminho UNC antes de relançar.
   * `ValidateAdminCredentials(string domain, string userName, string password, out string errorMessage)`: chama `LogonUserW` (`advapi32.dll`, `LOGON32_LOGON_INTERACTIVE = 2`), valida o token com `WindowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator)` e fecha o handle em `finally`. Traduz códigos Win32 comuns (`1326` senha/usuário incorreto, `1331`/`1907` conta bloqueada/expirada, `1058` `seclogon`) e diferencia claramente erro de autenticação de falta de permissão administrativa (`BRASFORT\Workstation Administrators`).
   * `RelaunchWithRunAs(...)` e `RelaunchWithCredentials(...)`: definem `WorkingDirectory = Environment.SystemDirectory` (evitando erro de ACL em Desktop/OneDrive), passam `--elevated-attempt` e tratam `Win32Exception` (`1223` cancelado, `1058` `seclogon`, `5`/`267` acesso ao caminho do `.exe`).
5. **`UI/ElevationCredentialDialog.cs`** *(Novo — WinForms C# 5.0 sem `.resx`)*:
   * Formulário modal no tema `#303841` / `#EFE8DD` / `#FF5722`, campo de usuário pré-preenchido com `Environment.UserDomainName + "\\"`, campo de senha mascarado (`UseSystemPasswordChar = true`), validação inline via `ElevationPolicy.ParseCredentials` + `ElevationService.ValidateAdminCredentials` e exposição da senha em `SecureString` somente para o `ProcessStartInfo`.
6. **`Program.cs`**:
   * Executa o fluxo de elevação antes de `ConfigLoader.LoadWithStatus`; após elevação confirmada, valida `AccessGate.IsConfigurationValid` e usa `AccessGate.ShouldPromptForPassword(loadResult, isElevated)` para decidir se abre `AccessGateDialog`.
7. **`config.example.json` e `AGENTS.md`**:
   * Documentar `SkipAccessGateWhenElevated` (`false` no template, explicando uso recomendado `true` em produção quando há `AccessGate` + elevação) e os novos arquivos `Core/` e `UI/`.

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Pular o `AccessGateDialog` usando argumento de linha de comando (`--skip-access-gate`)

*   **Pros:** Implementação trivial sem alterar `AppConfig` nem inspecionar tokens do Windows.
*   **Cons:** Qualquer usuário comum ou atalho pode invocar `TecnicoBrasfort.exe --skip-access-gate` via CMD/PowerShell e contornar a tela de senha, violando a política *fail-closed* definida no `AGENTS.md`.
*   **Reason for Rejection:** Rejeitada pela análise técnica: substituída por `SkipAccessGateWhenElevated` no `config.json` íntegro validado contra `WindowsBuiltInRole.Administrator` no token real do processo elevado.

### Alternative B: Manter `AccessGateDialog` sempre obrigatório mesmo após elevação administrativa

*   **Pros:** Defesa em profundidade máxima, exigindo a senha compartilhada de TI mesmo quando o usuário já elevou com uma conta administrativa.
*   **Cons:** Obriga o técnico a digitar duas senhas em todo atendimento remoto (primeiro a credencial de TI no UAC/prompt, depois a senha do painel).
*   **Reason for Rejection:** Rejected by author: preferência operacional por não autenticar novamente após confirmar elevação administrativa válida (`SkipAccessGateWhenElevated: true`), mantendo a opção de reativar via `config.json` (`false`).

### Alternative C: Alterar `app.manifest` de `requireAdministrator` para `asInvoker`

*   **Pros:** O executável sempre inicia sem bloqueio do UAC e decide internamente quando elevar, permitindo exibir mensagens personalizadas mesmo em máquinas com `ConsentPromptBehaviorUser = 0`.
*   **Cons:** Remove o ícone nativo de escudo UAC no Windows Explorer e força abertura de 2 processos em 100% das máquinas da frota (inclusive nas que já têm `EnableLUA = 1`).
*   **Reason for Rejection:** Rejeitada pela análise técnica: manter `requireAdministrator` preserva o fluxo nativo em estações `EnableLUA = 1`, acionando o detector interno apenas quando o UAC estiver desativado (`EnableLUA = 0`) ou suprimido.

### Alternative D: Relançar diretamente sem pré-validação via `LogonUserW`

*   **Pros:** Elimina ~40 linhas de P/Invoke (`advapi32.dll`).
*   **Cons:** Se a senha estiver errada ou a conta não pertencer ao grupo local `Administrators`, o processo pai encerra ou abre um segundo processo apenas para exibir erro e fechar, obrigando o técnico a reabrir o aplicativo e digitar tudo de novo.
*   **Reason for Rejection:** Rejeitada pela análise técnica: a pré-validação via `LogonUserW` oferece feedback inline imediato e distingue erro de senha de ausência de permissão administrativa (`Workstation Administrators`).

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Segurança e Privacidade:** Zero senhas em texto claro em memória gerenciada persistente (`SecureString` no `ProcessStartInfo` e `ZeroFreeBSTR` / `CloseHandle` em `finally`); nunca passar credenciais por argumentos CLI; preservação da política *fail-closed* quando `config.json` estiver ausente ou corrompido.
*   **Compatibilidade e Desempenho:** Compilação estrita em C# 5.0 (`csc.exe` `/warnaserror+`) sem novas referências externas ou pacotes NuGet; zero chamadas LDAP síncronas no startup.
*   **Rollout e Rollback:** A nova chave `SkipAccessGateWhenElevated` tem padrão `false` em memória; em caso de regressão em alguma estação, basta definir `SkipAccessGateWhenElevated: false` no `config.json` ou restaurar o executável `v2.0` anterior.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Target Files to Create/Modify

1. **`../../AGENTS.md`** (`Modify`)
   * **Type / Scope:** Governança e Arquitetura
   * **Proposed Changes:** Atualizar Seções 3 e 5 incluindo `Core/ElevationPolicy.cs`, `Core/ElevationService.cs`, `UI/ElevationCredentialDialog.cs` e a chave `SkipAccessGateWhenElevated` em `config.json`.
2. **`../../README.md`** (`Modify`)
   * **Type / Scope:** Documentação Operacional
   * **Proposed Changes:** Documentar o comportamento automático de elevação quando `EnableLUA = 0`, a dependência do grupo `Workstation Administrators` / `Administrators` local e do serviço `seclogon`, e o uso de `SkipAccessGateWhenElevated`.
3. **`../../config.example.json`** (`Modify`)
   * **Type / Scope:** Template de Configuração
   * **Proposed Changes:** Adicionar `"SkipAccessGateWhenElevated": false` ao template.
4. **`../../src/TecnicoBrasfort/Core/Models.cs`** (`Modify`)
   * **Type / Scope:** Contratos e Configuração (C# 5.0)
   * **Proposed Changes:** Adicionar `[DataMember] public bool SkipAccessGateWhenElevated { get; set; }` em `AppConfig`, inicializado como `false` em `SetDefaults()` (garantindo que o bypass só ocorra quando explicitamente habilitado no `config.json`).
5. **`../../src/TecnicoBrasfort/Core/AccessGate.cs`** (`Modify`)
   * **Type / Scope:** Controle de Acesso
   * **Proposed Changes:** Adicionar `public static bool ShouldPromptForPassword(ConfigLoadResult loadResult, bool isElevatedAdmin)`: retorna `false` somente se `loadResult != null && loadResult.FileFound && loadResult.ParseSucceeded && loadResult.Config != null` e (`!loadResult.Config.RequireAccessPassword` ou (`loadResult.Config.SkipAccessGateWhenElevated && isElevatedAdmin`)).
6. **`../../src/TecnicoBrasfort/Core/ElevationPolicy.cs`** (`Create`)
   * **Type / Scope:** Motor de Decisão de Elevação (Headless)
   * **Proposed Changes:** Definir `enum ElevationDecision` (`AlreadyElevated`, `RelaunchRunAs`, `PromptCredentials`, `BlockedConsentDeny`, `BlockedLoop`), `class UacPolicyState` (`bool EnableLua`, `int ConsentPromptBehaviorUser`), `class ParsedCredentials` (`string Domain`, `string UserName`), `Evaluate(...)`, `ParseCredentials(string rawUser, string defaultDomain)`, `HasElevationRetryFlag(string[] args)` e `BuildRetryArguments(string[] args)`.
7. **`../../src/TecnicoBrasfort/Core/ElevationService.cs`** (`Create`)
   * **Type / Scope:** Integração Win32 / Registro 64-bit
   * **Proposed Changes:** Implementar `IsCurrentProcessAdministrator()`, `ReadUacPolicy()` (via `RegistryView.Registry64`), `ResolveExecutablePath(string exePath)` (`WNetGetConnectionW` em `mpr.dll`), `ValidateAdminCredentials(...)` (`LogonUserW` em `advapi32.dll` + `WindowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator)` + `CloseHandle` em `finally`), `RelaunchWithRunAs(...)` e `RelaunchWithCredentials(...)` (`WorkingDirectory = Environment.SystemDirectory`, `--elevated-attempt`, tratamento de erros Win32 `1326`, `1058`, `1223`, `5`, `267`).
8. **`../../src/TecnicoBrasfort/UI/ElevationCredentialDialog.cs`** (`Create`)
   * **Type / Scope:** Diálogo WinForms C# 5.0 (sem `.resx`)
   * **Proposed Changes:** Criar formulário modal no tema `#303841` / `#EFE8DD` / `#FF5722` pré-preenchendo `Environment.UserDomainName + "\\"`, validando credenciais inline via `ElevationPolicy.ParseCredentials` + `ElevationService.ValidateAdminCredentials` antes de fechar com `DialogResult.OK`, e armazenando a senha em `SecureString` descartada no `Dispose()`.
9. **`../../src/TecnicoBrasfort/Program.cs`** (`Modify`)
   * **Type / Scope:** Ponto de Entrada WinForms
   * **Proposed Changes:** No início do `Main(string[] args)`, executar `ElevationService.IsCurrentProcessAdministrator()` + `ElevationPolicy.Evaluate(...)`:
     * `RelaunchRunAs` → `RelaunchWithRunAs` e encerrar processo atual.
     * `PromptCredentials` → abrir `ElevationCredentialDialog`, chamar `RelaunchWithCredentials` e encerrar processo atual.
     * `BlockedConsentDeny` / `BlockedLoop` → exibir `MessageBox` com diagnóstico claro (citando `BRASFORT\Workstation Administrators` / GPO) e retornar `1`.
     * `AlreadyElevated` → seguir para `ConfigLoader.LoadWithStatus`, `AccessGate.IsConfigurationValid` e `AccessGate.ShouldPromptForPassword(loadResult, true)` antes de abrir `AccessGateDialog` ou `MainForm`.
10. **`../../tests/TecnicoBrasfort.Tests/V2CoreTests.cs`** (`Modify`)
    * **Type / Scope:** Testes Unitários Headless
    * **Proposed Changes:** Adicionar testes cobrindo todas as ramificações de `ElevationPolicy.Evaluate`, parsing de credenciais (`DOMINIO\user`, UPN `user@dominio`, `.\local`, `user`), `HasElevationRetryFlag`/`BuildRetryArguments` e `AccessGate.ShouldPromptForPassword` (elevado com bypass ativo/inativo, não elevado, `config.json` ausente/inválido).

### Verification Plan

* **Build e Testes Headless:** Executar `powershell -ExecutionPolicy Bypass -File scripts/build.ps1 -RunTests` garantindo compilação `/target:winexe` com `/warnaserror+` em C# 5.0 e todos os testes unitários passando (`exit code 0`).
* **Validação Manual em Estação (`EnableLUA = 0`, ex.: `TI-1709`):**
  1. Copiar `TecnicoBrasfort.exe` + `config.json` (`SkipAccessGateWhenElevated: true`) para a Área de Trabalho do usuário padrão (`BRASFORT\joaozinho.teste`).
  2. Abrir o `.exe` e confirmar abertura do `ElevationCredentialDialog` pré-preenchido com `BRASFORT\`.
  3. Testar senha errada e conta sem admin local (confirmar diagnóstico inline sem fechar o app).
  4. Autenticar com conta de `Workstation Administrators`, confirmar abertura direta do `MainForm` (sem `AccessGateDialog`), cabeçalho `Admin: BRASFORT\<tecnico> | Usuario: BRASFORT\joaozinho.teste` e execução bem-sucedida de `sfc /scannow` e gravação de log em `Public\Desktop`.
