# Detecção Automática de Privilégio Administrativo e Elevação Assistida (Tecnico Brasfort v2.1)

*   **Author:** Renato França
*   **Status:** Approved
*   **Date:** 2026-11-24

--------------------------------------------------------------------------------

## Overview

Estações da frota Brasfort possuem configurações inconsistentes de Controle de Conta de Usuário (UAC): parte opera com UAC ativo (`EnableLUA = 1`) e parte com UAC desativado (`EnableLUA = 0`). Quando o técnico executa o `TecnicoBrasfort.exe` em uma estação com `EnableLUA = 0` logada com usuário padrão (como `BRASFORT\joaozinho.teste` na `TI-1709` via TeamViewer), o Windows ignora o manifesto `requireAdministrator` e abre o aplicativo sem privilégio administrativo. Como consequência, operações essenciais como `sfc /scannow`, `DISM`, `netsh`, reinício do `Spooler` e gravação de log secundário em `C:\Users\Public\Desktop\TecnicoBrasfort_Logs` falham por falta de permissão.

Esta atualização adiciona detecção automática de privilégio administrativo e do estado do UAC na inicialização (antes do `ConfigLoader` e do `AccessGateDialog`), conduzindo o técnico para a elevação assistida com sua própria credencial de TI (`DOMINIO\usuario` + senha, membro de `Workstation Administrators`), eliminando a dupla autenticação após o processo estar com token administrativo ativo e oferecendo diagnósticos específicos em caso de falha.

## The Problem

1. **Falha silenciosa do `requireAdministrator` quando `EnableLUA = 0`:** Embora o `app.manifest` já declare `<requestedExecutionLevel level="requireAdministrator" uiAccess="false" />`, o Windows só solicita elevação UAC quando `EnableLUA = 1`. Em máquinas com `EnableLUA = 0`, o executável abre diretamente no token padrão do usuário logado.
2. **Incompatibilidade mútua nos subsistemas Win32 de elevação e logon ao relançar:**
   *   Quando `EnableLUA = 0`, relançar o processo com `UseShellExecute = true` e `Verb = "runas"` não abre prompt de credenciais — o processo apenas reabre sem privilégios (gerando risco de loop infinito se não houver trava).
   *   Quando `EnableLUA = 1`, iniciar outro processo com usuário/senha (`CreateProcessWithLogonW` via `ProcessStartInfo`) gera um token filtrado (*Medium Integrity*) mesmo para administradores e falha imediatamente com Win32 Error `740 (ERROR_ELEVATION_REQUIRED)`.
   *   Alterações de GPO em `EnableLUA` só entram em vigor nos subsistemas ativos após reinicialização, podendo gerar divergência temporária entre o valor lido no Registro e o comportamento real do sistema.
3. **Dupla autenticação e risco de contorno de segurança:** Exigir a senha do painel (`AccessGateDialog`) depois que o técnico já autenticou sua conta administrativa de TI exige digitação redundante de senha em todo atendimento remoto. Porém, pular o `AccessGateDialog` via argumento de linha de comando (ex.: `--skip-access-gate`) criaria um bypass trivial via CMD ou atalho, quebrando a política *fail-closed* do aplicativo.
4. **Restrições de execução na Área de Trabalho e unidades mapeadas:** Quando o executável é copiado para a Área de Trabalho do usuário padrão (`C:\Users\<usuario>\Desktop`) ou aberto via letra de rede mapeada (`Z:\`), a troca de conta no relançamento pode falhar por perda de mapeamento de sessão, ACL de pastas redirecionadas/OneDrive (*Files On-Demand*) ou erro de `WorkingDirectory`.

## Goals

*   **Detecção no Startup:** Verificar no início da execução (antes de carregar configuração e abrir o painel de senha) se o processo atual possui privilégio de Administrador local e qual a política de UAC ativa na estação.
*   **Relançamento Adaptativo com Fallback Anti-Loop:**
    *   Quando `EnableLUA = 1` e o processo não estiver elevado: tentar relançamento via `runas` com trava de tentativa única; se retornar ainda sem elevação (ex.: Registro alterado sem reboot), fazer fallback uma única vez para o diálogo de credencial de TI.
    *   Quando `EnableLUA = 0` e o processo não estiver elevado: solicitar credencial de TI, pré-validar usuário/senha e privilégio local antes de relançar com trava de tentativa única (ou redirecionar para `runas` caso o token retornado seja *split token* limitado de UAC ativo).
*   **Diagnóstico Acionável:** Distinguir erro de autenticação (senha incorreta, conta bloqueada/expirada/desativada, DC inacessível), conta válida sem privilégio administrativo local (citando o grupo `Workstation Administrators` / `Administrators` local), serviço `seclogon` desativado, bloqueio por GPO de auto-negação (`ConsentPromptBehaviorUser = 0`) e falha de acesso ao executável em Desktop redirecionado/OneDrive.
*   **Eliminação Segura da Dupla Autenticação:** Permitir pular o `AccessGateDialog` mediante configuração explícita (`SkipAccessGateWhenElevated: true`) em um `config.json` íntegro quando o processo já possuir token administrativo real do Windows, mantendo bloqueio *fail-closed* se o arquivo faltar ou estiver corrompido.
*   **Resiliência de Caminhos e Auditoria:** Resolver letras de rede mapeadas para UNC (`WNetGetConnectionW`), executar o processo relançado a partir do diretório de sistema (`System32`) com `%TEMP%` válido e preservar a identificação distinta de `ElevatedAdmin` (técnico) e `InteractiveUser` (usuário final) nos registros de auditoria.
*   **Conformidade de Engenharia:** Código compatível com C# 5.0 estrito (`/warnaserror+`), zero `.resx`, zero NuGet e lógica de decisão/parsing testável em modo headless na suíte nativa.

## Non-Goals

*   Embutir ou salvar senhas administrativas de TI no código-fonte, no executável ou no `config.json`.
*   Contornar o UAC Secure Desktop em sessões do TeamViewer sem serviço instalado.
*   Alterar GPOs do Active Directory ou adicionar contas ao grupo local `Administrators` automaticamente sem privilégio prévio.
*   Utilizar `System.DirectoryServices.AccountManagement` ou consultas LDAP bloqueantes no startup.

## Open Questions

*   Nenhuma pergunta em aberto; todas as decisões de arquitetura e segurança foram consolidadas em [concepts_brief.md](./concepts_brief.md).

## Critical User Journeys (CUJs)

### CUJ 1: Atendimento em máquina com UAC desativado (`EnableLUA = 0`) a partir da Área de Trabalho do usuário padrão

*   **Given:** Estação `TI-1709` com `EnableLUA = 0`, usuário comum `BRASFORT\joaozinho.teste` logado, e `TecnicoBrasfort.exe` + `config.json` íntegro (`RequireAccessPassword: true` com hash válido e `SkipAccessGateWhenElevated: true`) na Área de Trabalho do usuário.
*   **When:** O técnico abre o `TecnicoBrasfort.exe` pelo TeamViewer.
*   **Then:** O app detecta ausência de privilégio administrativo e `EnableLUA = 0`, exibe `ElevationCredentialDialog` pré-preenchido com o domínio da sessão (`DOMINIO\`), pré-valida a credencial do técnico, relança o processo elevado a partir de `System32` (após garantir hidratação de `config.json`), valida a integridade do `config.json` e o token elevado, pula o `AccessGateDialog` sem pedir nova senha e abre o `MainForm` exibindo `Admin: DOMINIO\<tecnico> | Usuario: DOMINIO\joaozinho.teste`.

### CUJ 2: Atendimento em máquina com UAC ativo (`EnableLUA = 1`)

*   **Given:** Estação com `EnableLUA = 1` e `config.json` íntegro (`RequireAccessPassword: true` com hash válido e `SkipAccessGateWhenElevated: true`).
*   **When:** O técnico abre o `TecnicoBrasfort.exe` e informa sua credencial no prompt nativo do UAC do Windows (ou já inicia elevado).
*   **Then:** O processo nasce com token elevado de Administrador, valida o `config.json` e abre o `MainForm` diretamente sem exibir uma segunda tela de senha (`AccessGateDialog`). Caso chegue sem elevação (ex.: `__COMPAT_LAYER=RunAsInvoker`), limpa a variável e relança uma única vez via `runas`.

### CUJ 3: Credencial inválida ou conta sem permissão administrativa local

*   **Given:** Estação com `EnableLUA = 0` e o técnico digita senha incorreta ou uma conta que ainda não recebeu a GPO de `Workstation Administrators`.
*   **When:** O técnico confirma no `ElevationCredentialDialog`.
*   **Then:** A pré-validação intercepta a falha inline sem fechar o aplicativo, informando se o erro é de credencial/conta ou se a conta autenticou mas não pertence ao grupo local `Administrators` (orientando verificar a GPO de `Workstation Administrators`), permitindo tentar outra conta imediatamente.

### CUJ 4: Bloqueio fail-closed por falha de integridade do `config.json`

*   **Given:** Processo já elevado como Administrador, porém com `config.json` ausente, vazio, corrompido ou sem hash válido quando `RequireAccessPassword: true`.
*   **When:** O startup conclui a etapa de elevação e valida a configuração.
*   **Then:** O `AccessGate` bloqueia a abertura do `MainForm` com mensagem de erro *fail-closed* e encerra o aplicativo com código de saída `1`, mesmo que `SkipAccessGateWhenElevated` esteja configurado.

### CUJ 5: Diagnóstico de serviço `seclogon` desativado durante elevação

*   **Given:** Estação com `EnableLUA = 0`, serviço *Secondary Logon* (`seclogon`) desativado por GPO, e técnico confirmando credencial válida no `ElevationCredentialDialog`.
*   **When:** O diálogo tenta iniciar o processo elevado com a credencial informada.
*   **Then:** Como o relançamento ocorre antes de fechar o diálogo modal, o erro Win32 `1058` é capturado e exibido diretamente no próprio `ElevationCredentialDialog` com instrução para habilitar o serviço `seclogon` ou usar sessão administrativa direta, mantendo o aplicativo aberto para cancelamento ou nova tentativa.

--------------------------------------------------------------------------------

## Technical Plan (Architecture)

A arquitetura separa a máquina de decisão e parsing de credenciais em `Core/ElevationPolicy.cs` (sem dependências gráficas ou Win32, testável em modo headless), a integração de registro e APIs nativas em `Core/ElevationService.cs`, e o diálogo de credenciais em `UI/ElevationCredentialDialog.cs` (WinForms puro sem `.resx`), preservando `requireAdministrator` em `src/TecnicoBrasfort/app.manifest`.

### Fluxo de Startup e Elevação (`Program.cs`)

```mermaid
flowchart TD
    START["Program.Main(args)"] --> ADM{"Processo já é Administrador?"}
    ADM -->|Sim| TEMP["Garante diretório TEMP válido -> ConfigLoader"]
    ADM -->|Não| EVAL{"ElevationPolicy.Evaluate(isElevated, uac, flags)"}
    EVAL -->|"BlockedLoop (--elevated-cred)"| BLK["Exibe diagnóstico: conta sem Admin local / Workstation Administrators -> Encerra (1)"]
    EVAL -->|"BlockedConsentDeny"| DENY["Exibe diagnóstico: UAC Auto-Deny por GPO -> Encerra (1)"]
    EVAL -->|"RelaunchRunAs"| RUNAS["RelaunchWithRunAs(--elevated-runas)"]
    RUNAS -->|"Sucesso"| EXIT0["Encerra processo pai (0)"]
    RUNAS -->|"Cancelado (1223)"| EXIT1["Encerra silenciosamente (1)"]
    RUNAS -->|"Erro ao iniciar"| ERR1["Exibe erro -> Encerra (1)"]
    EVAL -->|"PromptCredentials (ou fallback de --elevated-runas)"| DLG["ElevationCredentialDialog (DOMINIO#92;)"]
    DLG -->|"Cancelar"| EXIT1
    DLG -->|"Validação + Relaunch OK"| EXIT0
    DLG -->|"Token limitado / Win32 740"| RUNAS
    DLG -->|"Erro senha / grupo / seclogon / ACL"| DLG
    TEMP --> VALID{"AccessGate.IsConfigurationValid()?"}
    VALID -->|Não| FAIL["Bloqueio Fail-Closed -> Encerra (1)"]
    VALID -->|Sim| PROMPT{"AccessGate.ShouldPromptForPassword()?"}
    PROMPT -->|Sim| GATE["AccessGateDialog"]
    PROMPT -->|Não| MAIN["MainForm (Admin: técnico | Usuario: final)"]
    GATE -->|OK| MAIN
    GATE -->|Cancelar| EXIT1
```

### Mudanças nos Componentes

1. **`Core/Models.cs` (`AppConfig`)**: Adicionar a opção `SkipAccessGateWhenElevated` (padrão `false` em memória), permitindo pular o `AccessGateDialog` somente quando explicitamente habilitada em um `config.json` íntegro.
2. **`Core/AccessGate.cs`**:
   *   Manter `IsConfigurationValid` inalterado (exigindo `AccessSaltBase64`/`AccessHashBase64` válidos sempre que `RequireAccessPassword: true`) para garantir compatibilidade com um mesmo `config.json` compartilhado entre estações `v2.0` e `v2.1`.
   *   Adicionar `ShouldPromptForPassword(ConfigLoadResult loadResult, bool isElevatedAdmin)` protegida primeiro por `IsConfigurationValid`: só dispensa o `AccessGateDialog` quando a configuração estiver íntegra e (`!RequireAccessPassword` ou `SkipAccessGateWhenElevated && isElevatedAdmin`).
3. **`Core/ElevationPolicy.cs`** *(Novo — Lógica Pura Headless)*:
   *   Centraliza a máquina de estados de decisão (`AlreadyElevated`, `RelaunchRunAs`, `PromptCredentials`, `BlockedConsentDeny`, `BlockedLoop`), o estado de política UAC com os padrões nativos do Windows, parsing/validação de formatos de usuário (`DOMINIO\usuario`, `usuario@dominio`, `.\usuario`, `usuario`), gerenciamento das flags anti-loop (`--elevated-runas` e `--elevated-cred`) reutilizando `ArgumentEscaper.JoinArguments`, extração de letra de unidade e tradução pura de códigos de erro Win32 para mensagens acionáveis.
4. **`Core/ElevationService.cs`** *(Novo — Integração Win32 e Registro 64-bit, sem referência a UI)*:
   *   Consulta privilégio do token atual, lê política UAC reutilizando `HostEnvironmentAdapter.OpenLocalMachineKey()`, resolve unidade mapeada para UNC (`WNetGetConnectionW`), pré-valida credenciais e privilégio administrativo (`LogonUserW` com detecção de *split token* limitado), e executa relançamento via `runas` ou via `CreateProcessWithLogonW` com limpeza de `__COMPAT_LAYER`, pré-hidratação de `config.json` e `WorkingDirectory = System32`.
5. **`UI/ElevationCredentialDialog.cs`** *(Novo — WinForms C# 5.0 sem `.resx`)*:
   *   Diálogo modal no padrão visual `FixedDialog` de `AccessGateDialog`, pré-preenchido com o domínio da sessão (quando distinto do nome da máquina), executando validação e relançamento **inline** dentro do evento de confirmação antes de fechar o formulário. Isso mantém a `SecureString` restrita a um único escopo local e exibe falhas pós-autenticação (`seclogon 1058`, ACL `5`/`267`, OneDrive `362`) no próprio diálogo.
6. **`Program.cs`**:
   *   Executa a detecção e o fluxo de elevação antes de `ConfigLoader.LoadWithStatus`. Ao confirmar privilégio elevado, valida/corrige o diretório `%TEMP%` do processo (para evitar falhas de ferramentas como `DISM.exe` quando o técnico não possui perfil local) e prossegue para `ConfigLoader` → `AccessGate` → `MainForm`.
   *   *Preservação automática da auditoria:* Não são necessárias alterações em `EnvironmentContext.cs`, `AuditLogger.cs` ou `MainForm.cs`, pois `EnvironmentContext.ResolveInteractiveUser()` já consulta o proprietário de `explorer.exe` no `SessionId` corrente, mantendo `ElevatedAdmin` (técnico) e `InteractiveUser` (usuário final) distintos.

### Build e Testes Headless

*   O script `scripts/build.ps1` já coleta automaticamente todos os arquivos `*.cs` de `Core/` e exclui `Program.cs` e `UI/` ao compilar `TecnicoBrasfort.Tests.exe` (sem `System.Windows.Forms`), não exigindo alterações no processo de build.
*   Toda a lógica pura de `ElevationPolicy` e `AccessGate.ShouldPromptForPassword` é coberta em modo headless por `tests/TecnicoBrasfort.Tests/V2CoreTests.cs`.

--------------------------------------------------------------------------------

## Alternatives Considered

### Alternative A: Pular o `AccessGateDialog` usando argumento de linha de comando (`--skip-access-gate`)

*   **Pros:** Implementação trivial sem alterar `AppConfig` nem inspecionar tokens do Windows.
*   **Cons:** Qualquer usuário comum ou atalho pode invocar `TecnicoBrasfort.exe --skip-access-gate` via CMD/PowerShell e contornar a tela de senha, violando a política *fail-closed* definida no `AGENTS.md`.
*   **Reason for Rejection:** Rejeitada pela análise técnica: substituída por `SkipAccessGateWhenElevated` no `config.json` íntegro validado contra `WindowsBuiltInRole.Administrator` no token real do processo elevado.

### Alternative B: Manter `AccessGateDialog` sempre obrigatório mesmo após elevação administrativa (ou usar apenas `RequireAccessPassword: false`)

*   **Pros:** Manter `AccessGateDialog` oferece duas barreiras independentes (credencial administrativa do Windows + senha compartilhada do painel), protegendo contra estações legadas onde o usuário final possua admin local indevidamente; já usar `RequireAccessPassword: false` evitaria adicionar uma nova chave.
*   **Cons:** Exigir o diálogo sempre obriga o técnico a digitar duas senhas em todo atendimento remoto; já desligar `RequireAccessPassword` em um `config.json` compartilhado removeria a senha também de binários `v2.0` ainda em uso na rede.
*   **Reason for Rejection:** Rejeitada pelo autor: preferência operacional por não autenticar novamente após confirmar elevação administrativa válida (`SkipAccessGateWhenElevated: true`), preservando o hash no `config.json` para compatibilidade com a `v2.0` e mantendo a opção de reexigir a dupla barreira via `SkipAccessGateWhenElevated: false`.

### Alternative C: Alterar `app.manifest` de `requireAdministrator` para `asInvoker`

*   **Pros:** O executável sempre inicia sem bloqueio do UAC e decide internamente quando elevar, permitindo exibir mensagens personalizadas mesmo em máquinas com `ConsentPromptBehaviorUser = 0`.
*   **Cons:** Remove o ícone nativo de escudo UAC no Windows Explorer e força abertura de 2 processos em 100% das máquinas da frota (inclusive nas que já têm `EnableLUA = 1`).
*   **Reason for Rejection:** Rejeitada pela análise técnica: manter `requireAdministrator` preserva o fluxo nativo em estações `EnableLUA = 1`, acionando o detector interno apenas quando o UAC estiver desativado (`EnableLUA = 0`) ou suprimido.

### Alternative D: Relançar diretamente sem pré-validação via `LogonUserW`

*   **Pros:** Elimina o P/Invoke contra `advapi32.dll`.
*   **Cons:** Se a senha estiver errada ou a conta não pertencer ao grupo local `Administrators`, o processo pai encerra ou abre um segundo processo apenas para exibir erro e fechar, obrigando o técnico a reabrir o aplicativo e digitar tudo de novo.
*   **Reason for Rejection:** Rejeitada pela análise técnica: a pré-validação via `LogonUserW` combinada ao relançamento inline no diálogo oferece feedback imediato e distingue erro de credencial, falta de permissão administrativa (`Workstation Administrators`) e falha de `seclogon`/ACL.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Segurança e Privacidade:** Minimizar exposição de credenciais em texto claro na memória: limpar imediatamente o campo de senha (`_txtPassword.Clear()`) após construir a `SecureString` local, zerar buffers não gerenciados (`Marshal.ZeroFreeBSTR`) e fechar handles nativos (`CloseHandle` / `using (WindowsIdentity ...)`) em blocos `finally`, nunca registrar nem passar senhas via linha de comando, e encerrar o processo pai não elevado imediatamente após o relançamento (`Environment.ExitCode = 0`). Reconhece-se que `SkipAccessGateWhenElevated: true` delega a barreira de entrada à governança do grupo local `Administrators`.
*   **Compatibilidade e Desempenho:** Compilação estrita em C# 5.0 (`csc.exe` `/warnaserror+`) sem novas referências externas ou pacotes NuGet; zero chamadas LDAP síncronas no startup.
*   **Rollout e Rollback:** A nova chave `SkipAccessGateWhenElevated` tem padrão `false` em memória; em caso de regressão ou necessidade de dupla barreira em alguma estação, basta definir `SkipAccessGateWhenElevated: false` no `config.json` ou restaurar o executável `v2.0` anterior.

--------------------------------------------------------------------------------

## Additional Resources

*   [AGENTS.md](../../AGENTS.md) — Governança, regras de Git, C# 5.0 estrito, isolamento em `00-anything/` e `graphify`.
*   [concepts_brief.md](./concepts_brief.md) — Síntese e decisões do brainstorm desta funcionalidade.
*   [tecnico_brasfort_v2_design.md](../04%20-%20design-tecnico-v2%202026-11-23/tecnico_brasfort_v2_design.md) — Design base da interface WinForms `v2`.

## Future Improvements

*   **Validação opcional por SID de grupo AD no token:** Permitir restringir o bypass do `AccessGateDialog` a uma lista configurável de grupos AD (ex.: `TrustedAdminGroups`) verificada diretamente no token elevado sem chamadas LDAP.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Target Files to Create/Modify

1.  **`AGENTS.md`** (`Modify`)
    *   **Type / Scope:** Governança e Documentação de Arquitetura
    *   **Proposed Changes:** Atualizar **Seção 2** (`6` formulários em vez de `5`), **Seção 4** (documentar a chave `SkipAccessGateWhenElevated` em `config.json`), **Seção 5** (incluir `Core/ElevationPolicy.cs`, `Core/ElevationService.cs` e `UI/ElevationCredentialDialog.cs`), **Seção 6** (fluxo de inicialização com detecção de elevação), **Seção 7** (`AppConfig`), **Seção 8** (regras de elevação/bypass e fallback de unidade mapeada) e adicionar entrada na tabela **`Histórico de alterações deste arquivo`**.
2.  **`README.md`** (`Modify`)
    *   **Type / Scope:** Documentação Operacional
    *   **Proposed Changes:** Documentar o fluxo automático de elevação quando `EnableLUA = 0`, a exigência do grupo `Workstation Administrators` / `Administrators` local e do serviço `seclogon`, a diferença de comportamento de unidades mapeadas (`Z:\`) entre `EnableLUA = 1` (bloqueado pelo Windows antes do `Main`) e `EnableLUA = 0` (resolvido via `WNetGetConnectionW`), e a instrução para habilitar `"SkipAccessGateWhenElevated": true` no `config.json` de produção.
3.  **`config.example.json`** (`Modify`)
    *   **Type / Scope:** Template de Configuração
    *   **Proposed Changes:** Adicionar `"SkipAccessGateWhenElevated": false` ao template.
4.  **`scripts/New-AccessPasswordHash.ps1`** (`Modify`)
    *   **Type / Scope:** Utilitário Local de Hash
    *   **Proposed Changes:** Incluir `SkipAccessGateWhenElevated = $false` no objeto JSON impresso ao final do script para manter paridade com `config.example.json`.
5.  **`src/TecnicoBrasfort/Core/Models.cs`** (`Modify`)
    *   **Type / Scope:** Contratos e Configuração (C# 5.0)
    *   **Proposed Changes:** Adicionar `[DataMember] public bool SkipAccessGateWhenElevated { get; set; }` em `AppConfig`, inicializado como `false` dentro do método existente `SetDefaults()` (invocado pelo construtor e por `[OnDeserializing]`).
6.  **`src/TecnicoBrasfort/Core/AccessGate.cs`** (`Modify`)
    *   **Type / Scope:** Controle de Acesso
    *   **Proposed Changes:** Adicionar `public static bool ShouldPromptForPassword(ConfigLoadResult loadResult, bool isElevatedAdmin)`: chamar primeiro `string error; if (!IsConfigurationValid(loadResult, out error)) return true;` e então retornar `false` apenas quando `!loadResult.Config.RequireAccessPassword || (loadResult.Config.SkipAccessGateWhenElevated && isElevatedAdmin)`.
7.  **`src/TecnicoBrasfort/Core/HostEnvironmentAdapter.cs`** (`Modify`)
    *   **Type / Scope:** Reúso de Acesso 64-bit ao Registro
    *   **Proposed Changes:** Promover `OpenLocalMachineKey()` de `private static` para `public static RegistryKey OpenLocalMachineKey()` para reutilização direta em `ElevationService.ReadUacPolicy()`.
8.  **`src/TecnicoBrasfort/Core/ElevationPolicy.cs`** (`Create`)
    *   **Type / Scope:** Motor de Decisão de Elevação (100% Headless, sem `System.Windows.Forms`)
    *   **Proposed Changes:**
        *   `public enum ElevationDecision { AlreadyElevated, RelaunchRunAs, PromptCredentials, BlockedConsentDeny, BlockedLoop }`
        *   `public class UacPolicyState`: `public bool EnableLua { get; set; }`, `public int ConsentPromptBehaviorUser { get; set; }`, com construtor definindo defaults nativos do Windows (`EnableLua = true; ConsentPromptBehaviorUser = 3;`).
        *   `public class ParsedCredentials`: `public string Domain { get; set; }`, `public string UserName { get; set; }`.
        *   `public static ElevationDecision Evaluate(bool isElevated, UacPolicyState uac, bool hasRunAsRetryFlag, bool hasCredRetryFlag)`:
            1. Se `isElevated` → `AlreadyElevated` (avaliado antes das flags de retry).
            2. Se `hasCredRetryFlag` → `BlockedLoop`.
            3. Se `hasRunAsRetryFlag` → `PromptCredentials` (fallback único caso `runas` tenha sido ignorado pelo kernel sem reboot).
            4. Se `uac != null && uac.EnableLua && uac.ConsentPromptBehaviorUser == 0` → `BlockedConsentDeny`.
            5. Se `uac == null || uac.EnableLua` → `RelaunchRunAs`; caso contrário → `PromptCredentials`.
        *   `public static ParsedCredentials ParseCredentials(string rawUser, string defaultDomain, string localMachineName)`: normaliza `DOMINIO\usuario` (`Domain = "DOMINIO"`, `UserName = "usuario"`), `.\usuario` (`Domain = localMachineName`), `usuario@dominio` (`Domain = null` para UPN no `LogonUserW`) e `usuario` simples (`Domain = defaultDomain`); rejeita/retorna `UserName = ""` para entradas vazias, `"BRASFORT\"`, `".\"` ou `"@dominio"`.
        *   `public static bool HasRetryFlag(string[] args, string flag)` (`StringComparison.OrdinalIgnoreCase`), `public static string BuildRetryArguments(string flag)` (delegando a `ArgumentEscaper.JoinArguments(new string[] { flag })`), `public static string ExtractDriveLetterPrefix(string path)` (retorna `"X:"` sem barra final ou `""`) e `public static string FormatElevationWin32Error(int nativeErrorCode, string exePath)` cobrindo códigos `1326`, `1330`, `1331`, `1793`, `1907`, `1909`, `1311`, `1385`, `1058`, `740`, `5`, `267`, `362`, `1223`.
9.  **`src/TecnicoBrasfort/Core/ElevationService.cs`** (`Create`)
    *   **Type / Scope:** Integração Win32 e Registro 64-bit (sem referência a `System.Windows.Forms`)
    *   **Proposed Changes:**
        *   `public static bool IsCurrentProcessAdministrator()` usando `using (WindowsIdentity identity = WindowsIdentity.GetCurrent())`.
        *   `public static UacPolicyState ReadUacPolicy()` usando `HostEnvironmentAdapter.OpenLocalMachineKey()` em `SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System` com fallback para os defaults `EnableLua = true` e `ConsentPromptBehaviorUser = 3`.
        *   `public static string ResolveExecutablePath(string exePath)`: usa `ElevationPolicy.ExtractDriveLetterPrefix(exePath)` (`"X:"`, sem `\`) com P/Invoke `WNetGetConnectionW` (`mpr.dll`), tratando `ERROR_MORE_DATA (234)` para buffers maiores e retornando `exePath` em fallback.
        *   `public static bool ValidateAdminCredentials(string domain, string userName, SecureString password, out bool isSplitTokenAdmin, out string errorMessage)`: P/Invoke `LogonUserW` (`advapi32.dll`, `LOGON32_LOGON_INTERACTIVE = 2`, `LOGON32_PROVIDER_DEFAULT = 0`, `IntPtr lpszPassword`, `string.IsNullOrEmpty(domain) ? null : domain`), `Marshal.SecureStringToBSTR` + `Marshal.ZeroFreeBSTR` e `CloseHandle` em `finally`; verifica `using (WindowsIdentity id = new WindowsIdentity(tokenHandle))` e `WindowsPrincipal.IsInRole(WindowsBuiltInRole.Administrator)`. Se `false`, consulta `GetTokenInformation(TokenElevationType)` (4 bytes): se `3` (`TokenElevationTypeLimited`), define `isSplitTokenAdmin = true` (desvio para `runas`); senão retorna mensagem orientando verificar grupo `Workstation Administrators` / `Administrators` local.
        *   `public static bool RelaunchWithRunAs(string exePath, out bool cancelledByUser, out string errorMessage)`: limpa `__COMPAT_LAYER`, resolve UNC, inicia com `UseShellExecute = true`, `Verb = "runas"`, `WorkingDirectory = Environment.SystemDirectory`, `Arguments = ElevationPolicy.BuildRetryArguments("--elevated-runas")` e trata `Win32Exception` (`1223` → `cancelledByUser = true`).
        *   `public static bool RelaunchWithCredentials(string exePath, string domain, string userName, SecureString password, out bool requiresRunAsFallback, out string errorMessage)`: limpa `__COMPAT_LAYER`, pré-toca `config.json` em `Path.GetDirectoryName(exePath)` (para hidratar OneDrive KFM), resolve UNC, inicia com `UseShellExecute = false`, `LoadUserProfile = false`, `Domain = domain ?? ""`, `UserName = userName`, `Password = password`, `WorkingDirectory = Environment.SystemDirectory`, `Arguments = ElevationPolicy.BuildRetryArguments("--elevated-cred")`; trata `Win32Exception` (`740` → `requiresRunAsFallback = true`; `1058`, `5`, `267`, `362` via `ElevationPolicy.FormatElevationWin32Error`).
        *   `public static void EnsureProcessTempDirectoryExists()`: se `!Directory.Exists(Path.GetTempPath())`, define `TEMP` e `TMP` do processo para `Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Windows), "Temp")`.
10. **`src/TecnicoBrasfort/UI/ElevationCredentialDialog.cs`** (`Create`)
    *   **Type / Scope:** Diálogo WinForms C# 5.0 (sem `.resx`)
    *   **Proposed Changes:** Formulário `FixedDialog` consistente com `AccessGateDialog` (`Segoe UI`, `SystemIcons.Shield`, `_lblStatus` em `Color.Firebrick`), recebendo `string exePath` e `out bool triggeredRunAsFallback`. Pré-preenche usuário com `Environment.UserDomainName + "\\"` apenas quando `!string.Equals(Environment.UserDomainName, Environment.MachineName, StringComparison.OrdinalIgnoreCase)` (caso contrário vazio) e em `OnShown` define `_txtUser.SelectionStart = _txtUser.Text.Length; _txtUser.SelectionLength = 0;`. No botão confirmar: constrói `using (SecureString secPwd = ...)` a partir de `_txtPassword.Text` e chama `_txtPassword.Clear()` imediatamente; chama `ElevationPolicy.ParseCredentials`, `ElevationService.ValidateAdminCredentials` e `ElevationService.RelaunchWithCredentials` **inline**; se `isSplitTokenAdmin || requiresRunAsFallback`, tenta `RelaunchWithRunAs`; em sucesso fecha com `DialogResult.OK`; em falha exibe erro no `_lblStatus` mantendo o diálogo aberto. Usa `protected override void Dispose(bool disposing)` chamando `base.Dispose(disposing)`.
11. **`src/TecnicoBrasfort/Program.cs`** (`Modify`)
    *   **Type / Scope:** Ponto de Entrada WinForms
    *   **Proposed Changes:**
        *   Resolve `string exePath = Assembly.GetEntryAssembly() != null ? Assembly.GetEntryAssembly().Location : Application.ExecutablePath;`.
        *   Executa `ElevationService.IsCurrentProcessAdministrator()`, `ElevationService.ReadUacPolicy()` e `ElevationPolicy.Evaluate(...)`:
            *   `RelaunchRunAs`: chama `RelaunchWithRunAs`; se sucesso `return 0`; se `cancelledByUser` (`1223`) `return 1` silencioso; se erro exibe `MessageBox` e `return 1`.
            *   `PromptCredentials`: abre `using (ElevationCredentialDialog dlg = new ElevationCredentialDialog(exePath))`; se `DialogResult.OK` `return 0`, caso contrário `return 1` silencioso.
            *   `BlockedConsentDeny`: exibe `MessageBox` explicando política de UAC Auto-Deny (`ConsentPromptBehaviorUser = 0`) por GPO e `return 1`.
            *   `BlockedLoop`: exibe `MessageBox` explicando que a conta autenticada não pertence ao grupo local `Administrators` / `Workstation Administrators` por GPO e `return 1`.
            *   `AlreadyElevated`: chama `ElevationService.EnsureProcessTempDirectoryExists()`, prossegue para `ConfigLoader.LoadWithStatus`, `AccessGate.IsConfigurationValid` e `if (AccessGate.ShouldPromptForPassword(loadResult, true))` antes de abrir `AccessGateDialog` e `MainForm`.
12. **`tests/TecnicoBrasfort.Tests/V2CoreTests.cs`** (`Modify`)
    *   **Type / Scope:** Testes Unitários Headless
    *   **Proposed Changes:** Adicionar testes cobrindo todas as ramificações de `ElevationPolicy.Evaluate` (`AlreadyElevated` mesmo com retry flag, `BlockedLoop`, fallback de `--elevated-runas` para `PromptCredentials`, `BlockedConsentDeny`, `RelaunchRunAs`, `PromptCredentials`), `ParseCredentials` (`DOMINIO\user`, `user@dominio` com `Domain == null`, `.\local`, `user` simples, `""`, `"BRASFORT\"`, `".\"`, `"@dom"`), `BuildRetryArguments` (via `ArgumentEscaper`), `ExtractDriveLetterPrefix`, `FormatElevationWin32Error` (`1326`, `1909`, `1330`, `1331`, `1907`, `1311`, `1058`, `740`, `5`, `267`, `362`) e `AccessGate.ShouldPromptForPassword` (elevado com `SkipAccessGateWhenElevated` `true`/`false`, `config.json` com hash ausente ainda retornando `true`, `config.json` corrompido).

### Verification Plan

*   **Build, Testes Headless e Grafo (na raiz do repositório):**
    1. Executar `powershell -ExecutionPolicy Bypass -File scripts/build.ps1 -RunTests` garantindo compilação `/target:winexe` com `/warnaserror+` em C# 5.0 e todos os testes unitários passando (`exit code 0`).
    2. Executar `graphify update .` mantendo `graphify-out/` sincronizado conforme `AGENTS.md`.
*   **Validação Manual em Estações:**
    1. **Cenário `EnableLUA = 0` (`TI-1709`, Desktop do usuário padrão):** Usar `config.json` com `"RequireAccessPassword": true`, hash PBKDF2 válido e `"SkipAccessGateWhenElevated": true`; validar abertura do `ElevationCredentialDialog` com `DOMINIO\`, cursor ao fim do prefixo, erro inline em senha errada e em conta sem admin local, elevação com conta `Workstation Administrators`, abertura direta do `MainForm` (sem `AccessGateDialog`), cabeçalho `Admin: DOMINIO\<tecnico> | Usuario: DOMINIO\joaozinho.teste`, execução de `sfc /scannow` e log em `Public\Desktop`.
    2. **Cenário `EnableLUA = 1` (UAC ativo):** Validar prompt UAC nativo (e fallback `runas` quando aberto com `__COMPAT_LAYER=RunAsInvoker`), abertura direta do `MainForm` sem `AccessGateDialog` e saída silenciosa (`1`) ao cancelar UAC.
    3. **Cenário Fail-Closed:** Remover ou corromper `config.json` e confirmar que o processo elevado bloqueia a entrada no `MainForm` mesmo com `SkipAccessGateWhenElevated`.
