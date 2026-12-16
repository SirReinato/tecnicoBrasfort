# Goldfish Annotated Review Report

**Target:** `00-anything/05 - elevacao-adm-assistida 2026-11-24/elevacao_adm_assistida_design.md` (`lines 1..204`)

## Prioritized Findings & AI Suggestions

### [CA-01] [`Stage 7/8 Design & Zoom Out`] - Severity: Blocker
*   **Affected Scope:** [lines 17-20, 78-86, 102-112](./elevacao_adm_assistida_design.md#L78-L86) (`Fluxo de Startup`, `ElevationPolicy`, `ElevationService`)
*   **Discrepancy Description:** Alterações de GPO em `EnableLUA` só vigoram nos subsistemas ativos após reboot, gerando dois falsos bloqueios com flag única `--elevated-attempt` e sem checagem de *split token* (`TokenElevationTypeLimited = 3`).
*   **Rationale:** Se `EnableLUA = 1` no Registro mas kernel em `0`, `runas` não eleva e dispara falso `BlockedLoop`. Se `EnableLUA = 0` no Registro mas kernel em `1`, `LogonUserW` retorna token limitado (`IsInRole(Admin) == false`) e `RelaunchWithCredentials` falha com Win32 `740`.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Adotar duas flags de tentativa única (`--elevated-runas` e `--elevated-cred`), limpar `__COMPAT_LAYER`, checar `GetTokenInformation(TokenElevationType) == 3` e tratar Win32 `740` resolve a desincronização sem o peso de `TokenLinkedToken`.
*   ***Proposed Edit:***
    *   Location: `Technical Plan` e `Detailed Implementation Plan` (`ElevationPolicy.cs`, `ElevationService.cs`, `Program.cs`)
    *   Change: Substituir `--elevated-attempt` por `--elevated-runas` / `--elevated-cred`, limpar `__COMPAT_LAYER` antes de relançar, e adicionar fallback de `TokenElevationTypeLimited (3)` e Win32 `740` para `RelaunchWithRunAs`.

### [CA-02] [`Stage 7/9 Design & Implementation Readiness`] - Severity: Blocker
*   **Affected Scope:** [lines 29, 86, 105, 110-112, 182](./elevacao_adm_assistida_design.md#L105-L112) (`ValidateAdminCredentials`, `RelaunchWithCredentials`, `ResolveExecutablePath`)
*   **Discrepancy Description:** Contratos Win32/BCL críticos incorretos ou omissos: `lpszDomain = ""` em vez de `null` para UPN em `LogonUserW`; omissão de `UseShellExecute = false` no `.NET Framework 4.8`; `WNetGetConnectionW` sem fatiamento `"X:"` e tratamento `234`; falta de fallback de `%TEMP%` com `LoadUserProfile = false` e pré-hidratação OneDrive KFM.
*   **Rationale:** Sem essas garantias, UPN falha com `1326`/`87`, `Process.Start` lança `InvalidOperationException`, `WNetGetConnectionW` falha com `1200`, e `DISM.exe` falha quando o técnico não possui perfil prévio na estação.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Especificar exatamente os contratos Win32/BCL no plano evita falhas em runtime na `TI-1709` e em estações com OneDrive KFM.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan` (Itens 7 e 9)
    *   Change: Passar `string.IsNullOrEmpty(domain) ? null : domain` no `LogonUserW`; explicitar `UseShellExecute = false` e `LoadUserProfile = false`; redirecionar `TEMP`/`TMP` para `C:\Windows\Temp` se `Path.GetTempPath()` não existir; fatiar `"X:"` e tratar `234` em `WNetGetConnectionW`; pré-tocar `config.json` antes de trocar de token.

### [CA-03] [`Stage 5/6/7/8/9`] - Severity: Blocker
*   **Affected Scope:** [lines 66, 85-86, 111-116, 152, 182-192](./elevacao_adm_assistida_design.md#L111-L116) (`ElevationCredentialDialog`, `ElevationService`, `Program.cs`, `NFR`)
*   **Discrepancy Description:** `LogonUserW` autentica direto no `lsass.exe` e não detecta `seclogon` desativado (`1058`) nem ACL de `.exe` (`5`/`267`), que só ocorrem no `CreateProcessWithLogonW`. Além disso, há contradição entre `string password` (linha 111) e `SecureString` + `ZeroFreeBSTR` (linha 152), omissão de `protected override void Dispose(bool disposing)` (`CS0108`), e ausência dos códigos de saída do `Program.Main`.
*   **Rationale:** No fluxo atual, o diálogo fecharia antes do `RelaunchWithCredentials` e falharia fora do formulário.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Executar `ValidateAdminCredentials` + `RelaunchWithCredentials` inline dentro do handler de confirmação do `ElevationCredentialDialog` mantém `SecureString` em um único `using` local, exibe `1058`/`5`/`267`/`362` inline e simplifica `Program.cs` (`0` no relançamento, `1` silencioso no cancelamento/`1223`, `1` após `MessageBox` em bloqueio).
*   ***Proposed Edit:***
    *   Location: `Technical Plan`, `Non-Functional Requirements` e `Detailed Implementation Plan` (Itens 7, 8 e 9)
    *   Change: Padronizar `ValidateAdminCredentials(..., SecureString password, ...)`, executar validação + relançamento inline no `ElevationCredentialDialog`, calibrar o NFR de memória (limpeza do `TextBox` + `ZeroFreeBSTR` + saída imediata do processo pai) e explicitar `protected override void Dispose(bool disposing)` e códigos de retorno de `Main`.

### [CA-04] [`Stage 9 Codebase Details & Style`] - Severity: Blocker
*   **Affected Scope:** [lines 162-164, 197-204](./elevacao_adm_assistida_design.md#L162-L164) (`AGENTS.md` e `Verification Plan`)
*   **Discrepancy Description:** O plano cita *"Seções 3 e 5"* do `AGENTS.md` para `config.json`, mas `config.json` está na **Seção 4**; também omite atualizações nas Seções 2, 6, 7, 8, na tabela `Histórico de alterações` e a execução de `graphify update .`.
*   **Rationale:** Regras obrigatórias 1 e 6 do `AGENTS.md` exigem sincronização dessas seções e do grafo `graphify-out/`.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Corrigir a numeração e incluir `graphify update .` garante conformidade integral com a governança do repositório.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan` (Item 1) e `Verification Plan`
    *   Change: Especificar `Seções 2, 4, 5, 6, 7, 8 e Histórico de alterações` no Item 1 e adicionar `graphify update .` no `Verification Plan`.

### [CA-05] [`Stage 6/7/8/9`] - Severity: Major
*   **Affected Scope:** [lines 82-85, 103-109, 179-191](./elevacao_adm_assistida_design.md#L103-L109) (`UacPolicyState` e `Evaluate`)
*   **Discrepancy Description:** `default(int) == 0` para `ConsentPromptBehaviorUser` coincide com `BlockedConsentDeny` (Auto-Deny); falta precedência explícita em `Evaluate` e mensagens distintas para `BlockedConsentDeny` vs `BlockedLoop`.
*   **Rationale:** Sem defaults do Windows (`EnableLua = true`, `ConsentPromptBehaviorUser = 3`), máquinas sem essa chave explícita no Registro seriam bloqueadas indevidamente.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Inicializar `UacPolicyState` e o fallback de `ReadUacPolicy()` com os valores padrão do Windows elimina falsos bloqueios.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan` (Itens 6, 7 e 9)
    *   Change: Definir construtor `UacPolicyState` (`EnableLua = true; ConsentPromptBehaviorUser = 3`), checar `isElevated` antes das flags de retry em `Evaluate` e separar mensagens de `BlockedConsentDeny` e `BlockedLoop`.

### [CA-06] [`Stage 5/7/8/9`] - Severity: Major
*   **Affected Scope:** [lines 31, 87-100, 152, 168-176, 201](./elevacao_adm_assistida_design.md#L97-L100) (`SkipAccessGateWhenElevated` e `AccessGate`)
*   **Discrepancy Description:** `ShouldPromptForPassword` não delegava primeiro para `IsConfigurationValid`, e faltava documentar a relação entre `SkipAccessGateWhenElevated`, a coexistência `v2.0`/`v2.1` e a exigência de hash PBKDF2 quando `RequireAccessPassword: true`.
*   **Rationale:** Sem chamar `IsConfigurationValid`, um `config.json` com `RequireAccessPassword: true` e hash vazio poderia pular o prompt indevidamente; e o plano de verificação precisa explicitar `RequireAccessPassword: true` + hash válido + `SkipAccessGateWhenElevated: true`.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Manter `IsConfigurationValid` intacto (exigindo hash válido quando `RequireAccessPassword: true`), proteger `ShouldPromptForPassword` chamando `IsConfigurationValid` primeiro, e justificar `SkipAccessGateWhenElevated` pela compatibilidade com `config.json` compartilhado entre `v2.0` e `v2.1` + fronteira de confiança do grupo `Administrators` local.
*   ***Proposed Edit:***
    *   Location: `Technical Plan`, `Non-Functional Requirements`, `Detailed Implementation Plan` (Item 5) e `Verification Plan`
    *   Change: Proteger `ShouldPromptForPassword` com `IsConfigurationValid(loadResult, out error)` e explicitar o pré-requisito de hash válido e a fronteira de segurança de admins locais.

### [CA-07] [`Stage 5/8/9`] - Severity: Major
*   **Affected Scope:** [lines 109, 179-182](./elevacao_adm_assistida_design.md#L179-L182) (`Reúso Core/`)
*   **Discrepancy Description:** `ReadUacPolicy()` duplicava `OpenLocalMachineKey()` de `HostEnvironmentAdapter.cs` e `BuildRetryArguments` não citava `ArgumentEscaper.JoinArguments` (regra do `AGENTS.md` §9); faltava reforçar que `Core/` não pode referenciar `System.Windows.Forms`.
*   **Rationale:** O filtro headless de `scripts/build.ps1` compila todo `Core/*.cs` sem `System.Windows.Forms`.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Reaproveitar helpers existentes reduz duplicação e garante compilação headless limpa.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan`
    *   Change: Promover `HostEnvironmentAdapter.OpenLocalMachineKey()` para `public static` e reutilizá-lo; usar `ArgumentEscaper.JoinArguments` para formatar flags; passar `exePath` a partir de `Program.cs` (`Assembly.GetEntryAssembly().Location`).

### [CA-08] [`Stage 6/7`] - Severity: Major
*   **Affected Scope:** [lines 41-93, 155-157](./elevacao_adm_assistida_design.md#L62-L93) (`Open Questions`, `CUJs`, `Mermaid`, `Additional Resources`, `Future Improvements`)
*   **Discrepancy Description:** Faltavam seções do template (`Open Questions`, `Build e Testes Headless`, `Additional Resources`, `Future Improvements`), explicação de como `EnvironmentContext` preserva `InteractiveUser`, `CUJ 4` misturava dois cenários (`config.json` vs `seclogon`), e o Mermaid tinha `DOMAIN\\`, nó de ação em vez de losango para `Evaluate` e arestas incompletas.
*   **Rationale:** Melhora legibilidade, aderência ao template e validação visual do fluxograma.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Completar as seções, dividir `CUJ 4` em `CUJ 4` e `CUJ 5`, e corrigir o Mermaid torna o documento completo e autossuficiente.
*   ***Proposed Edit:***
    *   Location: `FeatureRange (1..157)`
    *   Change: Adicionar seções faltantes com links Markdown, explicar `EnvironmentContext` (owner de `explorer.exe`), separar `CUJ 4` e `CUJ 5` e atualizar o diagrama Mermaid (`DOMINIO#92;`, losango, cancelamento e encerramento do pai).

### [CA-09] [`Stage 5/8/9`] - Severity: Major
*   **Affected Scope:** [lines 26-33, 97-119, 177-195](./elevacao_adm_assistida_design.md#L97-L119) (`Altitude` e `Assinaturas`)
*   **Discrepancy Description:** `FeatureRange` continha detalhes de implementação (`[DataMember]`, expressões booleanas, códigos numéricos Win32), enquanto `DetailedRange` abreviava assinaturas com `(...)` e omitia o método puro de tradução de erros Win32 (`1326`, `1330`, `1331`, `1793`, `1907`, `1909`, `1311`, `1385`, `1058`, `740`, `5`, `267`, `362`).
*   **Rationale:** Separação limpa entre especificação de produto (`FeatureRange`) e contratos exatos de código (`DetailedRange`).
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Limpar `FeatureRange` e explicitar assinaturas completas + `FormatElevationWin32Error` em `ElevationPolicy` permite implementação sem ambiguidades e cobertura unitária headless.
*   ***Proposed Edit:***
    *   Location: `Goals`, `Technical Plan` e `Detailed Implementation Plan`
    *   Change: Elevar o nível de abstração em `FeatureRange` e detalhar todas as assinaturas completas + `FormatElevationWin32Error` no `Detailed Implementation Plan`.

### [CA-10] [`Stage 7/9 Style & Readiness`] - Severity: Major
*   **Affected Scope:** [lines 18, 80-91, 134, 197-204](./elevacao_adm_assistida_design.md#L197-L204) (`Estilo`, `Idioma` e `Verification Plan`)
*   **Discrepancy Description:** Expressão imprecisa *"no kernel do Windows"* (linha 18), *"Rejected by author:"* em inglês (linha 134), acentuação removida no Mermaid, e `Verification Plan` sem cenários para `EnableLUA = 1` e `config.json` fail-closed.
*   **Rationale:** Precisão técnica e cobertura completa dos CUJs na verificação.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Calibrar termos técnicos, padronizar português e completar o plano de verificação.
*   ***Proposed Edit:***
    *   Location: `The Problem`, `Mermaid`, `Alternative B` e `Verification Plan`
    *   Change: Usar *"nos subsistemas Win32 de elevação e logon do Windows"*, *"Rejeitada pelo autor:"*, restaurar acentos no Mermaid e adicionar cenários de `EnableLUA = 1` e `config.json` ausente/corrompido no `Verification Plan`.

### [CA-11] [`Stage 5/7/8`] - Severity: Nit
*   **Affected Scope:** [lines 30, 81, 111, 182, 191](./elevacao_adm_assistida_design.md#L182-L191)
*   **Discrepancy Description:** Evitar literal `"BRASFORT\"` hardcoded em `src/` (`AGENTS.md` Regra #5) e deixar prefixo em branco quando `Environment.UserDomainName == Environment.MachineName`.
*   **Rationale:** Portabilidade e conformidade com a regra de zero dados internos no código.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Pequeno ajuste de texto e regra no diálogo que mantém o código agnóstico a domínio.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan` (Itens 6, 7 e 8)
    *   Change: Usar prefixo vazio quando `UserDomainName == MachineName` e referenciar genericamente `Workstation Administrators` / `Administrators` local nos textos de diagnóstico em `src/`.

### [CA-12] [`Stage 5/8/9`] - Severity: Nit
*   **Affected Scope:** [lines 114, 185](./elevacao_adm_assistida_design.md#L185)
*   **Discrepancy Description:** `ElevationCredentialDialog` propunha estilização customizada diferente de `AccessGateDialog` (`FixedDialog`) e não posicionava o cursor ao final do texto pré-preenchido (`SelectionStart = Text.Length`).
*   **Rationale:** Sem `SelectionStart` no `OnShown`, o WinForms seleciona `DOMAIN\` inteiro e o técnico sobrescreve o prefixo ao começar a digitar.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Alinha ergonomia e consistência visual com o `AccessGateDialog`.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan` (Item 8)
    *   Change: Seguir padrão `FixedDialog` do `AccessGateDialog` e definir `SelectionStart = Text.Length; SelectionLength = 0;` em `OnShown`.

### [CA-13] [`Stage 6/9`] - Severity: Nit
*   **Affected Scope:** [lines 98, 162-199](./elevacao_adm_assistida_design.md#L162-L199)
*   **Discrepancy Description:** Caminho relativo com `../../`, omissão de `SetDefaults()` no `AppConfig`, falta de menção explícita a `using (WindowsIdentity ...)` e snippet de `New-AccessPasswordHash.ps1` sem `SkipAccessGateWhenElevated = $false`.
*   **Rationale:** Clareza documental e higiene de handles.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Padroniza caminhos a partir da raiz do repositório e melhora completude.
*   ***Proposed Edit:***
    *   Location: `Detailed Implementation Plan`
    *   Change: Padronizar caminhos relativos à raiz do repositório, citar `SetDefaults()`, `using (WindowsIdentity ...)` e atualizar `scripts/New-AccessPasswordHash.ps1` para incluir `SkipAccessGateWhenElevated = $false` no snippet.

### [CA-14] [`Stage 7`] - Severity: Nit
*   **Affected Scope:** [lines 1-154](./elevacao_adm_assistida_design.md#L1-L154)
*   **Discrepancy Description:** Pequenos ajustes ortográficos/formatação (`Auto-Detecção` -> `Detecção Automática`, `Técnico` vs `Tecnico Brasfort`, `WNetGetConnection` vs `WNetGetConnectionW`, remoção de `"100%"`/`"claramente"`/`"autenticamente"`, `**Given:**`).
*   **Rationale:** Consistência editorial e ortográfica.
*   ***AI Suggestion:*** PROPOSE FIX
*   ***Justification:*** Ajustes rápidos junto com a revisão do documento.
*   ***Proposed Edit:***
    *   Location: Todo o documento
    *   Change: Padronizar título, grafia `WNetGetConnectionW`, negritos com dois-pontos internos e linguagem objetiva.
