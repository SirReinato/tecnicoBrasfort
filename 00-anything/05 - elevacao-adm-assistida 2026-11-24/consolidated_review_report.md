# Consolidated Review Report — Detecção Automática de Privilégio Administrativo e Elevação Assistida (v2.1)

* **Target Document:** [elevacao_adm_assistida_design.md](./elevacao_adm_assistida_design.md) (`FeatureRange: 1..157`, `DetailedRange: 158..204`)
* **Stage Reports:**
  * Stage 5 (Initial Zoom Out): [zoom_out_report.md](./zoom_out_report.md)
  * Stage 6 (Comprehension Test): [comprehension_report.md](./comprehension_report.md)
  * Stage 7 (Critic Review): [critic_report.md](./critic_report.md)
  * Stage 8 (Intermediate Zoom Out): [intermediate_zoom_out_report.md](./intermediate_zoom_out_report.md)
  * Stage 9 (Implementation Readiness): [implementation_readiness_report.md](./implementation_readiness_report.md)

**Consolidated Summary:** `4 🔴 Blockers` | `6 🟡 Majors` | `4 🟢 Nits`

---

## Consolidated Action Items

### 🔴 Blockers

#### CA-01. Tratar desincronização Registro vs. Kernel (`EnableLUA` sem reboot) e Split Tokens (`TokenElevationTypeLimited`)
* **Origins:** `D7-1`, `Z8-1`
* **Impact:** Alterações de GPO em `EnableLUA` só vigoram no kernel após reboot, causando falso bloqueio de loop quando `Verb = "runas"` é ignorado ou falsa rejeição de conta legítima quando `LogonUserW` retorna um *split token* filtrado (`TokenElevationTypeLimited = 3`).
* **Action Required:**
  1. Substituir `--elevated-attempt` por duas flags distintas de tentativa única (`--elevated-runas` e `--elevated-cred`) e limpar `__COMPAT_LAYER` antes de relançar: se `--elevated-runas` chegar não elevado, fazer fallback único para `ElevationCredentialDialog` (`--elevated-cred`).
  2. Em `ValidateAdminCredentials`, quando `WindowsPrincipal.IsInRole(Administrator)` for `false`, ler `GetTokenInformation(TokenElevationType)` (4 bytes): se retornar `3` (`TokenElevationTypeLimited`), ou se `RelaunchWithCredentials` capturar `Win32Exception(740)`, acionar fallback para `RelaunchWithRunAs("--elevated-runas")` sem precisar de `TokenLinkedToken`.

#### CA-02. Corrigir contratos Win32/BCL críticos (`LogonUserW` `null` em UPN, `UseShellExecute = false`, `WNetGetConnectionW` `"X:"` e fallback de `%TEMP%`)
* **Origins:** `D7-2`, `D7-4`, `IR9-3`
* **Impact:** Passar `Domain = ""` em vez de `null` para UPN quebra `LogonUserW` (`1326`/`87`); omitir `UseShellExecute = false` lança `InvalidOperationException` no `.NET Framework 4.8`; passar `"Z:\..."` em `WNetGetConnectionW` falha com `1200`; e `LoadUserProfile = false` pode apontar `%TEMP%` para pasta inexistente, quebrando `DISM.exe`.
* **Action Required:**
  1. Em `ValidateAdminCredentials`, converter `string.IsNullOrEmpty(domain) ? null : domain` ao chamar `LogonUserW` e rejeitar `UserName` vazio antes do P/Invoke.
  2. Em `RelaunchWithCredentials`, explicitar `UseShellExecute = false`, `LoadUserProfile = false` e `psi.Domain = domain ?? ""`; no startup elevado, se `!Directory.Exists(Path.GetTempPath())`, redirecionar `TEMP` e `TMP` do processo para `C:\Windows\Temp`.
  3. Em `ResolveExecutablePath`, extrair os 2 caracteres `"X:"` (sem `\`), tratar `ERROR_MORE_DATA (234)` e pré-tocar `config.json` antes da troca de token para hidratar arquivos OneDrive KFM (exibindo orientação para `C:\Temp` / UNC em erros `5`, `267`, `362`).

#### CA-03. Executar `RelaunchWithCredentials` inline no `ElevationCredentialDialog` e reconciliar `SecureString` + erro `1058` (`seclogon`)
* **Origins:** `Z5-2`, `C6-3`, `C6-4`, `D7-3`, `Z8-2`, `IR9-2`, `IR9-4`
* **Impact:** `LogonUserW` autentica direto no `lsass.exe` e não detecta `seclogon` desativado (`1058`) nem bloqueio de ACL (`5`, `267`), que só ocorrem no `CreateProcessWithLogonW`. Além disso, expor `SecureString` para fora do form contradiz `string password` na linha 111 e induz erro `CS0108` se `Dispose()` não usar `protected override void Dispose(bool disposing)`.
* **Action Required:**
  1. Padronizar `ValidateAdminCredentials(string domain, string userName, SecureString password, out bool isSplitTokenAdmin, out string errorMessage)` usando `Marshal.SecureStringToBSTR` + `Marshal.ZeroFreeBSTR` em `finally`.
  2. Executar `ValidateAdminCredentials` + `RelaunchWithCredentials` **dentro** do clique de confirmação do `ElevationCredentialDialog` (mantendo `SecureString` em um `using` local e limpando `_txtPassword.Clear()`), exibindo falhas `1058`, `5`, `267`, `362` inline antes de fechar com `DialogResult.OK`.
  3. Calibrar a redação do NFR de Segurança (linha 152) e explicitar códigos de saída do `Program.Main` (`0` após relançar filho com sucesso; `1` silencioso em cancelamento pelo usuário/`1223`; `1` após `MessageBox` em bloqueio).

#### CA-04. Corrigir numeração de seções do `AGENTS.md` e incluir governança obrigatória (`Histórico` + `graphify update .`)
* **Origins:** `IR9-1`
* **Impact:** O plano manda editar *"Seções 3 e 5"* do `AGENTS.md` para `config.json`, mas `config.json` fica na **Seção 4**, além de omitir `Seções 2, 6, 7, 8`, a tabela obrigatória `Histórico de alterações` e `graphify update .`.
* **Action Required:** Atualizar o Item 1 do plano para citar `Seções 2, 4, 5, 6, 7, 8 e Histórico de alterações` do `AGENTS.md` e adicionar `graphify update .` ao `Verification Plan`.

---

### 🟡 Majors

#### CA-05. Definir defaults do SO em `UacPolicyState` (`EnableLua = true`, `ConsentPromptBehaviorUser = 3`) e precedência do `Evaluate`
* **Origins:** `C6-2`, `D7-5`, `Z8-1`, `IR9-6`
* **Action Required:** Inicializar `UacPolicyState` e o fallback de `ReadUacPolicy()` com `EnableLua = true` e `ConsentPromptBehaviorUser = 3` (evitando falso `BlockedConsentDeny` por `default(int) == 0`), avaliar `isElevated` antes das flags de retry, e separar as mensagens de `BlockedConsentDeny` e `BlockedLoop`.

#### CA-06. Alinhar `SkipAccessGateWhenElevated` com `AccessGate.IsConfigurationValid` (sem exigir hash fictício quando dispensado)
* **Origins:** `Z5-1`, `D7-5`, `Z8-3`, `IR9-6`
* **Action Required:** Documentar o propósito de `SkipAccessGateWhenElevated` (permitir que um único `config.json` mantenha senha ativa para `v2.0` ou cenários não-bypass e pule a segunda senha quando elevado na `v2.1`, além de registrar a fronteira de confiança do grupo `Administrators` local), proteger `ShouldPromptForPassword` com `IsConfigurationValid` e permitir que `IsConfigurationValid` dispense `AccessSaltBase64`/`AccessHashBase64` quando `SkipAccessGateWhenElevated == true` e o processo atual já estiver elevado (ou documentar explicitamente a exigência do hash no `config.json`).

#### CA-07. Reaproveitar `HostEnvironmentAdapter.OpenLocalMachineKey` e `ArgumentEscaper.JoinArguments`, mantendo `Core/` livre de UI
* **Origins:** `Z5-3`, `Z8-4`, `IR9-5`
* **Action Required:** Promover `HostEnvironmentAdapter.OpenLocalMachineKey()` para `public static` e reutilizá-lo em `ReadUacPolicy()`; formatar flags de relançamento com `ArgumentEscaper.JoinArguments`; passar `exePath` a partir de `Program.cs` (`Assembly.GetEntryAssembly().Location`) sem referenciar `System.Windows.Forms` em `Core/`.

#### CA-08. Completar seções do template, corrigir Mermaid (`#92;`, losango, saídas) e separar `CUJ 4` em dois CUJs atômicos
* **Origins:** `C6-1`, `S7-1`, `S7-2`, `S7-3`
* **Action Required:** Adicionar `## Open Questions`, `### Build e Testes Headless` (explicando globbing do `build.ps1` e preservação automática do `InteractiveUser` pelo `EnvironmentContext.cs`), `## Additional Resources` (com links Markdown) e `## Future Improvements`; corrigir `DOMINIO#92;`, losango de decisão e arestas de saída/cancelamento no Mermaid; dividir `CUJ 4` em `CUJ 4` (`config.json` fail-closed) e `CUJ 5` (`seclogon` desativado).

#### CA-09. Preservar altitude arquitetural em `FeatureRange` e especificar assinaturas completas em `DetailedRange`
* **Origins:** `Z5-4`, `Z5-5`, `Z8-5`, `IR9-6`
* **Action Required:** Remover código/atributos/constantes numéricas de `Goals` e `Technical Plan`, e substituir todas as reticências `(...)` no `Detailed Implementation Plan` pelas assinaturas completas em C# 5.0 (incluindo mapeamento puro de erros Win32 `1326`, `1330`, `1331`, `1793`, `1907`, `1909`, `1311`, `1385`, `1058`, `740`, `5`, `267`, `362`).

#### CA-10. Expandir `Verification Plan` (`EnableLUA = 1`, `config.json` fail-closed, `graphify`) e calibrar termos de subsistema/idioma
* **Origins:** `ST7-1`, `IR9-7`
* **Action Required:** Substituir *"no kernel do Windows"* por *"nos subsistemas Win32 de elevação e logon do Windows"*, traduzir *"Rejected by author:"* para *"Rejeitada pelo autor:"*, restaurar acentuação no Mermaid e incluir verificação de `EnableLUA = 1` e `config.json` ausente/corrompido no `Verification Plan`.

---

### 🟢 Nits

* **CA-11 (`Z5-7`, `Z8-6`):** Não fixar literal `"BRASFORT\"` em `src/` (`AGENTS.md` Regra #5); usar `Environment.UserDomainName` dinamicamente (deixando o campo vazio caso `UserDomainName == MachineName`) e citar genericamente o grupo `Workstation Administrators` / `Administrators` local.
* **CA-12 (`Z5-6`, `Z8-6`, `IR9-8`):** Alinhar `ElevationCredentialDialog` ao estilo `FixedDialog` limpo do `AccessGateDialog` e posicionar o cursor no fim do prefixo (`SelectionStart = Text.Length; SelectionLength = 0`) em `OnShown`.
* **CA-13 (`C6-5`, `C6-6`, `IR9-9`):** Explicitar `SetDefaults()` existente em `Core/Models.cs`, envolver `WindowsIdentity` em blocos `using`, incluir `SkipAccessGateWhenElevated = $false` no snippet do `scripts/New-AccessPasswordHash.ps1` e padronizar caminhos relativos à raiz do repositório.
* **CA-14 (`ST7-2`, `S7-4`, `S7-6`):** Padronizar título (`Detecção Automática...` e `Tecnico Brasfort`), `WNetGetConnectionW`, remoção de advérbios/intensificadores (`"100%"`, `"claramente"`, `"autenticamente"`), dois-pontos dentro do negrito (`**Given:**`) e espaçamento de listas.

---

## Traceability Matrix

| Raw Finding ID | Stage & Reviewer | Severity | Mapped Action Item |
| :--- | :--- | :--- | :--- |
| `Z5-1` | Stage 5 (`egm-zoom-out`) | 🟡 Major | `CA-06` |
| `Z5-2` | Stage 5 (`egm-zoom-out`) | 🟡 Major | `CA-03` |
| `Z5-3` | Stage 5 (`egm-zoom-out`) | 🟡 Major | `CA-07` |
| `Z5-4` | Stage 5 (`egm-zoom-out`) | 🟡 Major | `CA-09` |
| `Z5-5` | Stage 5 (`egm-zoom-out`) | 🟡 Major | `CA-09` |
| `Z5-6` | Stage 5 (`egm-zoom-out`) | 🟢 Nit | `CA-12` |
| `Z5-7` | Stage 5 (`egm-zoom-out`) | 🟢 Nit | `CA-11` |
| `C6-1` | Stage 6 (`egm-comprehension`) | 🟡 Major | `CA-08` |
| `C6-2` | Stage 6 (`egm-comprehension`) | 🟡 Major | `CA-05` |
| `C6-3` | Stage 6 (`egm-comprehension`) | 🟡 Major | `CA-03` |
| `C6-4` | Stage 6 (`egm-comprehension`) | 🟡 Major | `CA-03` |
| `C6-5` | Stage 6 (`egm-comprehension`) | 🟢 Nit | `CA-13` |
| `C6-6` | Stage 6 (`egm-comprehension`) | 🟢 Nit | `CA-08`, `CA-13` |
| `D7-1` | Stage 7 (`egm-design`) | 🔴 Blocker | `CA-01` |
| `D7-2` | Stage 7 (`egm-design`) | 🔴 Blocker | `CA-02` |
| `D7-3` | Stage 7 (`egm-design`) | 🟡 Major | `CA-03` |
| `D7-4` | Stage 7 (`egm-design`) | 🟡 Major | `CA-02` |
| `D7-5` | Stage 7 (`egm-design`) | 🟡 Major | `CA-05`, `CA-06` |
| `D7-6` | Stage 7 (`egm-design`) | 🟢 Nit | `CA-11` |
| `S7-1` | Stage 7 (`egm-structural`) | 🟡 Major | `CA-08` |
| `S7-2` | Stage 7 (`egm-structural`) | 🟡 Major | `CA-08` |
| `S7-3` | Stage 7 (`egm-structural`) | 🟡 Major | `CA-08` |
| `S7-4` / `S7-5` / `S7-6` | Stage 7 (`egm-structural`) | 🟢 Nit | `CA-10`, `CA-14` |
| `ST7-1` | Stage 7 (`egm-style`) | 🟡 Major | `CA-10` |
| `ST7-2` | Stage 7 (`egm-style`) | 🟢 Nit | `CA-14` |
| `Z8-1` | Stage 8 (`egm-zoom-out`) | 🟡 Major | `CA-01`, `CA-05` |
| `Z8-2` | Stage 8 (`egm-zoom-out`) | 🟡 Major | `CA-03` |
| `Z8-3` | Stage 8 (`egm-zoom-out`) | 🟡 Major | `CA-06` |
| `Z8-4` | Stage 8 (`egm-zoom-out`) | 🟡 Major | `CA-07` |
| `Z8-5` | Stage 8 (`egm-zoom-out`) | 🟡 Major | `CA-09` |
| `Z8-6` | Stage 8 (`egm-zoom-out`) | 🟢 Nit | `CA-11`, `CA-12` |
| `IR9-1` | Stage 9 (`egm-codebase-details` / `style`) | 🔴 Blocker | `CA-04` |
| `IR9-2` | Stage 9 (`egm-codebase-details` / `readiness`) | 🔴 Blocker | `CA-03` |
| `IR9-3` | Stage 9 (`egm-readiness` / `codebase-details`) | 🔴 Blocker | `CA-02`, `CA-03` |
| `IR9-4` | Stage 9 (`egm-codebase-details`) | 🟡 Major | `CA-03` |
| `IR9-5` | Stage 9 (`egm-codebase-details` / `readiness`) | 🟡 Major | `CA-07` |
| `IR9-6` | Stage 9 (`egm-readiness` / `style`) | 🟡 Major | `CA-05`, `CA-06`, `CA-09` |
| `IR9-7` | Stage 9 (`egm-style` / `readiness`) | 🟡 Major | `CA-10` |
| `IR9-8` | Stage 9 (`egm-readiness` / `codebase-details`) | 🟢 Nit | `CA-12` |
| `IR9-9` | Stage 9 (`egm-codebase-details` / `style`) | 🟢 Nit | `CA-13` |
