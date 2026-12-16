# Tecnico Brasfort v2 — Painel GUI WinForms, Combos, Segundo Plano, Controle de Acesso e Fechamento de Chamado

*   **Author:** Renato França
*   **Status:** Draft
*   **Date:** 2026-11-23

--------------------------------------------------------------------------------

## Overview

A versão 2 do **Tecnico Brasfort** evolui o executável CLI atual (`v1`) para uma aplicação desktop nativa em **Windows Forms (WinForms)** sobre **C# 5.0 / .NET Framework 4.8** (`/target:winexe`, mantendo binário único abaixo de 1 MB, zero pacotes NuGet em runtime, zero arquivos `.resx` e compilação direta via `csc.exe` v4.0.30319).

A interface gráfica oferece seleção múltipla livre por checkboxes, 5 combos pré-montados para rotinas recorrentes, atalhos separados para ferramentas externas do Windows, botão `[?]` em cada opção (explicando o que faz e exibindo o comando CMD/PowerShell copiável), execução em fila tolerante a falhas com modal de progresso e modo em segundo plano visível ao usuário final, aviso final de necessidade de reinicialização, controle de acesso por senha via hash PBKDF2-SHA256 com salt em `config.json` (cumprindo a regra de Zero Segredos do `AGENTS.md`) e geração automática de resumo de fechamento de chamado.

## The Problem

Embora a `v1` em console resolva a execução dos comandos Windows e AD com logs em `ProgramData`, o uso em campo revelou cinco limitações operacionais:

1.  **Execução unitária sem fila nem combos:** O técnico precisa selecionar uma opção por vez, aguardar a conclusão e acionar a próxima manualmente, aumentando o tempo de atendimento em rotinas compostas (como limpeza lógica contra travamentos).
2.  **Falta de transparência rápida sobre cada ação:** Ao treinar novos analistas ou decidir se vale rodar um comando em um cenário específico, o menu CLI não explica o que cada item faz nem fornece o comando CMD/PowerShell equivalente para uso avulso.
3.  **Janela de console bloqueante durante rotinas longas:** Ao rodar `DISM` ou `SFC`, o técnico precisa manter a janela de console aberta à frente do atendimento, sem um modo discreto em segundo plano que ainda sinalize ao usuário final que há manutenção ativa na máquina.
4.  **Ausência de trava de acesso na pasta compartilhada da rede:** Como o executável fica disponível na pasta de rede para os técnicos, é necessário exigir uma senha básica de acesso na abertura do painel (sem expor segredos no código-fonte ou no repositório Git).
5.  **Falta de resumo consolidado para fechamento de chamado e reinício:** O técnico precisa ler o log técnico linha a linha para montar o texto de encerramento do ticket e verificar manualmente se alguma etapa executada exige reinicialização do computador.

## Goals

*   Entregar executável WinForms único (`/target:winexe`, abaixo de 1 MB, C# 5.0 / `.NET Framework 4.8`, sem DLLs extras nem `.resx`), compilado por `scripts/build.ps1` via `csc.exe` v4.0.30319 com `/warnaserror+`.
*   Desacoplar os módulos (`Modules/`) e o `AuditLogger` de `Console.WriteLine` por meio de `IExecutionObserver` e retorno estruturado `ActionExecutionResult`, mantendo `scripts/build.ps1 -RunTests` executando 100% dos testes unitários de forma headless (sem abrir janelas).
*   Disponibilizar seleção múltipla livre por checkboxes, 5 combos pré-montados (com o Combo 1 na ordem técnica correta `Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS`) e seção separada de Ferramentas Rápidas (`ncpa.cpl`, `resmon.exe`, Backup de drivers, Windows Update settings, Ver logs).
*   Incluir botão `[?]` em todas as ações exibindo descrição clara, nível de impacto, tempo estimado e comando exato ou equivalente com botão **"Copiar comando"** (usando `[STAThread]` no `Program.Main`).
*   Executar fila tolerante a falhas (em erro de uma etapa, registra e avança para a próxima) com confirmação pré-voo única para ações destrutivas/remotas, cancelamento cooperativo, modal de progresso, modo em segundo plano com banner visual compacto (`TopMost`, informativo para o usuário final e sem botão Cancelar exposto) + `NotifyIcon` na bandeja, e detecção consolidada de **Reinicialização Necessária**.
*   Proteger a abertura do painel por senha única validada contra **hash PBKDF2-SHA256 com salt** armazenado exclusivamente em `config.json` (gitignored, política **fail-closed** quando `config.json` faltar ou estiver inválido, zero segredos hardcoded no código ou no Git) + script auxiliar `scripts/New-AccessPasswordHash.ps1`.
*   Gerar e gravar automaticamente o resumo de **Fechamento de Chamado** junto aos logs ao final da fila (protegendo contra perda em quedas de acesso remoto), exibindo-o na tela final com botão **"Copiar fechamento"**.

## Non-Goals

*   Armazenamento de senha em texto claro no código-fonte, no executável `.exe` ou no repositório Git.
*   Validação de acesso por grupo do Active Directory (descartada pelo autor em favor de senha única via `config.json`).
*   Manter a interface CLI antiga (`ConsoleMenu.cs` será removida na `v2`).
*   Integração direta via API com sistemas de chamados (GLPI, Jira, ServiceNow etc.).
*   Uso de WPF, WinUI, arquivos `.resx` ou pacotes NuGet em runtime.

## Open Questions

Nenhuma questão em aberto; todas as decisões foram fechadas no brainstorm ([concepts_brief.md](../03%20-%20painel-gui-combos-chamado%202026-11-23/concepts_brief.md)).

## Critical User Journeys (CUJs)

### CUJ 1: Abertura protegida por senha na pasta de rede, consulta ao `[?]` e Combo 1 em segundo plano

*   **Given:** O técnico abre `TecnicoBrasfort.exe` a partir do caminho UNC da pasta de rede (`\\servidor\ti\TecnicoBrasfort.exe`) onde há um `config.json` válido com o hash PBKDF2 configurado.
*   **When:** O técnico informa a senha na tela de acesso, clica no botão `[?]` do `DISM /RestoreHealth` para conferir o comando e depois seleciona o combo **Limpeza Lógica / Travamentos**, iniciando a fila e clicando em **"Minimizar para Segundo Plano"**.
*   **Then:** O painel valida a senha em tempo constante, exibe o modal `[?]` com opção de copiar o comando, executa `Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS` em thread de fundo mantendo um banner visual compacto visível para o usuário final (*"Suporte TI Brasfort em andamento — Não desligue o computador"*), grava o fechamento de chamado em disco ao concluir e restaura o resumo final informando se é necessário reiniciar.

### CUJ 2: Seleção livre tolerante a falhas, confirmação pré-voo e Fechamento de Chamado

*   **Given:** O técnico está autenticado no painel principal e precisa rodar diagnóstico de rede junto com agendamento de reparo de disco sem usar nenhum combo pré-pronto.
*   **When:** O técnico marca livremente `Reset de rede`, `Testes de conectividade` e `Agendar reparo de disco C: no próximo boot`, confirma o aviso pré-voo único de impacto remoto/reboot, e uma das etapas retorna código de saída diferente de zero.
*   **Then:** A fila não trava no meio por prompts interativos, continua executando as etapas seguintes mesmo após falha parcial, detecta a necessidade de reinício, grava automaticamente o resumo de fechamento de chamado junto aos logs e disponibiliza o botão **"Copiar fechamento"** na tela final.

### CUJ 3: Uso independente de Ferramentas Rápidas com fila ativa ou ociosa

*   **Given:** O painel principal está aberto (com ou sem uma fila em execução em segundo plano).
*   **When:** O técnico aciona uma das Ferramentas Rápidas separadas (como `Abrir Conexoes de Rede`, `Backup dos drivers` ou `Ver registro de acoes deste PC`).
*   **Then:** A ferramenta rápida executa sem interferir na seleção de checkboxes nem na fila em lote, e qualquer gravação no `AuditLogger` ocorre de forma thread-safe (`lock`) sem erro de concorrência em arquivo.

## Technical Plan (Architecture)

### Arquitetura e Fluxo de Dados (v2 WinForms)

```text
TecnicoBrasfort.exe (/target:winexe | [STAThread] | app.manifest: requireAdministrator + dpiAware)
  │
  ▼
Program.cs (Application.ThreadException + AppDomain.UnhandledException)
  ├─► ConfigLoader (carrega config.json no startup; retorna ConfigLoadResult com status de integridade)
  ├─► AccessGate + AccessGateDialog (valida senha via PBKDF2-SHA256 com salt; fail-closed se inválido/ausente)
  ├─► EnvironmentContext + AuditLogger (thread-safe com lock; grava logs e fechamentos em disco)
  └─► MainForm (3 zonas: Cabeçalho | 5 Combos + Limpar | Lista de Ações + [?] + Ferramentas Rápidas)
        │
        ├─► [?] ──► ActionHelpDialog (descrição, impacto, tempo estimado e comando copiável)
        ├─► [Ferramentas Rápidas] ──► Execução direta (ncpa.cpl, resmon, backup drivers, WU, logs)
        └─► [Executar Selecionadas]
              └─► Confirmação Pré-Voo (se houver ação destrutiva/remota/reboot)
                    └─► ExecutionProgressForm (thread worker via BatchExecutionEngine + IExecutionObserver)
                          ├─► [Minimizar] ──► BackgroundStatusBannerForm (TopMost) + NotifyIcon
                          └─► [Ao Concluir] ──► TicketSummaryBuilder (salva em disco + "Copiar fechamento" + Status Reboot)
```

### Componentes Principais da Camada `Core/`

1.  **`AccessGate` (Autenticação Fail-Closed):**
    *   Valida a senha digitada contra o par `AccessSaltBase64` + `AccessHashBase64` (PBKDF2-SHA256 com `AccessIterations` configurável no `config.json`), usando comparação em tempo constante.
    *   Quando o controle de acesso estiver habilitado, se o `config.json` estiver ausente, corrompido ou sem hash válido, a abertura é bloqueada imediatamente (fail-closed). Um script auxiliar (`scripts/New-AccessPasswordHash.ps1`) gera o bloco JSON localmente sem expor senhas no Git.
2.  **`ActionCatalog` (Fonte Única da Verdade):**
    *   Centraliza todas as ações executáveis em lote (incluindo a separação de verificar disco `C:` em leitura vs. agendamento no próximo boot), os 5 combos pré-montados (Combo 1 na ordem `Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS`), as Ferramentas Rápidas e os metadados de ajuda `[?]` (diferenciando comando direto de comando equivalente quando a execução usa API nativa do Windows).
3.  **`BatchExecutionEngine` e `IExecutionObserver`:**
    *   Desacopla os módulos (`Modules/*`) e o `AuditLogger` de `Console.WriteLine`, redirecionando toda saída e erro para o observador da UI (com marshal seguro para a thread gráfica) ou para fakes em memória nos testes unitários.
    *   Executa a fila selecionada em thread dedicada de forma tolerante a falhas (registra erro e avança para a próxima etapa) e propaga cancelamento cooperativo até o `ProcessRunner` (encerrando o processo filho e alertando caso o técnico solicite cancelamento durante `DISM` ou `SFC`).
    *   Agrega o indicador **Reinicialização Necessária** combinando ações marcadas com exigência de reboot, código de saída `3010` e checagem de chaves de reboot pendente no Registro do Windows.
4.  **`TicketSummaryBuilder` e `AuditLogger` (Thread-Safe):**
    *   Gera o resumo de **Fechamento de Chamado** (PC, usuário, data/hora, duração total, status `[OK]`/`[FALHA]`/`[CANCELADO]` de cada ação e indicação de reinício).
    *   Protege as operações de escrita com `lock` e grava automaticamente o arquivo de fechamento junto aos logs ao término da fila, garantindo persistência mesmo se a conexão remota cair.

### Camada `UI/` (WinForms em Código C# 5.0 sem `.resx`)

*   Todos os 5 formulários (`AccessGateDialog`, `MainForm`, `ActionHelpDialog`, `ExecutionProgressForm`, `BackgroundStatusBannerForm`) são construídos em código C# 5.0 puro usando contêineres responsivos (`TableLayoutPanel`, `FlowLayoutPanel`), evitando arquivos `.resx` para manter a compilação direta via `csc.exe`.
*   `ConsoleMenu.cs` é removido e o projeto passa a compilar como `/target:winexe` com `[STAThread]` no `Program.Main` (exigido por `Clipboard.SetText`) e `dpiAware` no `app.manifest`.
*   O `BackgroundStatusBannerForm` permanece compacto e visível no canto inferior direito (`TopMost`, sem roubar foco e sem botão Cancelar exposto ao usuário final) acompanhado de `NotifyIcon` (descartado com `Dispose()` no encerramento).

### Build e Testes Headless

*   `scripts/build.ps1` adiciona `/target:winexe`, `/r:System.Windows.Forms.dll` e `/r:System.Drawing.dll`, mantendo o executável único abaixo de 1 MB.
*   A suíte `TestRunner.cs` (`scripts/build.ps1 -RunTests`) permanece 100% headless, testando `AccessGate`, `ActionCatalog`, `BatchExecutionEngine` e `TicketSummaryBuilder` sem abrir formulários.

## Alternatives Considered

### Alternative A: Senha fixa (hardcoded) no código-fonte ou no `.exe`

*   **Pros:** Nenhuma dependência de `config.json` para validar a entrada.
*   **Cons:** Viola as Seções 4 e 11 do `AGENTS.md` (Zero Segredos) e pode ser extraída em segundos por inspeção de strings ou decompiladores `.NET` (`ILSpy`/`dnSpy`).
*   **Reason for Rejection:** Rejeitada pela análise técnica e pelo `AGENTS.md`: risco de exposição direta de credenciais no repositório e no binário.

### Alternative B: Validação por Grupo do Active Directory (ou modelo Híbrido AD + senha)

*   **Pros:** Evita digitar senha após o UAC para contas de domínio no grupo de TI e permite revogação individual.
*   **Cons:** Adiciona lógica de consulta de grupos/SIDs e exige exceção para contas locais/LAPS fora do domínio.
*   **Reason for Rejection:** Rejeitada pelo autor: preferência por controle simples via senha única configurada como hash PBKDF2-SHA256 no `config.json`.

### Alternative C: Encerrar o processo principal ao fechar durante a execução de uma fila

*   **Pros:** Fechamento imediato sem manter ícone na bandeja.
*   **Cons:** Interromperia etapas seguintes da fila, impediria a gravação do resumo de fechamento de chamado e não avisaria sobre necessidade de reinício.
*   **Reason for Rejection:** Rejeitada pela análise técnica: substituída pelo modo segundo plano com janela visual compacta (`TopMost`) + `NotifyIcon` na bandeja.

### Alternative D: WPF, WinUI ou WinForms com Designer `.resx`

*   **Pros:** Layout declarativo em XAML ou designer visual arrasta-e-solta.
*   **Cons:** Exige `.NET SDK`, `msbuild` ou `resgen.exe`, quebrando a compilação direta via `csc.exe` v4.0.30319 disponível na máquina atual.
*   **Reason for Rejection:** Rejeitada pela análise técnica: WinForms construído em código C# 5.0 puro compila diretamente via `csc.exe` sem dependências externas.

--------------------------------------------------------------------------------

## Non-Functional Requirements

*   **Segurança e Privacidade:** Zero senhas em texto claro no código-fonte, no `.exe` ou no Git; validação PBKDF2-SHA256 com salt e comparação em tempo constante; política fail-closed quando `RequireAccessPassword` estiver ativo e `config.json` faltar ou estiver inválido; recomendação de ACL NTFS restrita na pasta compartilhada da rede.
*   **Desempenho e Responsividade:** Executável único `/target:winexe` abaixo de 1 MB; execução da fila em thread worker dedicada para manter a UI responsiva; suporte a `dpiAware` em monitores com escala 125%/150%.
*   **Resiliência e Rollback:** Escrita thread-safe (`lock`) no `AuditLogger`; persistência automática do resumo de fechamento antes da interação do técnico (resiliente a quedas de acesso remoto); rollback imediato substituindo o `.exe` pela versão `v1` anterior.

--------------------------------------------------------------------------------

### Additional Resources

*   [AGENTS.md](../../AGENTS.md) — Governança, regras de Git, C# 5.0 estrito, isolamento em `00-anything/` e `graphify`.
*   [tecnico_brasfort_design.md](../02%20-%20design-tecnico%202026-11-23/tecnico_brasfort_design.md) — Design base da `v1` CLI.
*   [concepts_brief.md](../03%20-%20painel-gui-combos-chamado%202026-11-23/concepts_brief.md) — Síntese do brainstorm da `v2`.

### Future Improvements

*   **Combos customizáveis via `config.json`:** Permitir que a equipe adicione novos combos sem recompilar o executável.
*   **Camada adicional opcional por Grupo AD:** Liberar acesso automático para membros de um grupo AD específico sem perder o fallback de senha.
*   **Envio central de fechamentos:** Copiar automaticamente o resumo de fechamento para um compartilhamento central da TI após o atendimento.

--------------------------------------------------------------------------------

## Detailed Implementation Plan

### Restrição de Compilação (C# 5.0 Estrito + WinForms sem `.resx`)

Todo o código-fonte em `src/` e `tests/` deve respeitar estritamente a sintaxe **C# 5.0** (`<LangVersion>5</LangVersion>`): proibido uso de interpolação `$"..."`, operador `?.`, `nameof()`, inicializadores de auto-propriedades, expression-bodied members (`=>`), `out var` ou `using var`. Toda a interface WinForms é construída em código C# 5.0 puro sem arquivos `.resx`.

### Target Files to Create/Modify/Delete

#### Governança, Configuração e Build

1.  **`../../AGENTS.md`** (`Modify`)
    *   **Type / Scope:** Governança e Documentação de Arquitetura
    *   **Proposed Changes:** Atualizar Seções 1, 2, 3, 4, 5, 6, 7, 8, 11 e Histórico de alterações para refletir a interface WinForms (`/target:winexe`, `System.Windows.Forms`, `System.Drawing`), os novos arquivos `Core/` e `UI/`, remoção de `ConsoleMenu.cs`, novas chaves de controle de acesso em `config.json` e o script `scripts/New-AccessPasswordHash.ps1`.
2.  **`../../README.md`** (`Modify`)
    *   **Type / Scope:** Documentação Humana
    *   **Proposed Changes:** Documentar o painel gráfico WinForms, a geração do hash de senha via `scripts/New-AccessPasswordHash.ps1`, a política fail-closed do `config.json`, o modo segundo plano e o resumo de fechamento de chamado.
3.  **`../../config.example.json`** (`Modify`)
    *   **Type / Scope:** Template de Configuração
    *   **Proposed Changes:** Adicionar `RequireAccessPassword` (`false` no exemplo genérico), `AccessSaltBase64` (`""`), `AccessHashBase64` (`""`) e `AccessIterations` (`100000`).
4.  **`../../scripts/build.ps1`** (`Modify`)
    *   **Type / Scope:** Script de Build e Testes Headless
    *   **Proposed Changes:** Alterar o executável principal para `/target:winexe`, adicionar `/r:System.Windows.Forms.dll` e `/r:System.Drawing.dll` em `$BclRefs`, e excluir `UI\*.cs` além de `Program.cs` na compilação de `dist\TecnicoBrasfort.Tests.exe` (mantendo os testes unitários 100% headless).
5.  **`../../scripts/New-AccessPasswordHash.ps1`** (`Create`)
    *   **Type / Scope:** Utilitário Local de Hash
    *   **Proposed Changes:** Script PowerShell interativo (`Read-Host -AsSecureString`) usando `System.Security.Cryptography.Rfc2898DeriveBytes` (`SHA256`, 100000 iterações, salt aleatório de 16 bytes) para gerar e exibir o bloco JSON (`RequireAccessPassword`, `AccessSaltBase64`, `AccessHashBase64`, `AccessIterations`) pronto para colar no `config.json`.
6.  **`../../src/TecnicoBrasfort/TecnicoBrasfort.csproj`** (`Modify`)
    *   **Type / Scope:** Projeto C# (`net48`, `WinExe`)
    *   **Proposed Changes:** Alterar `<OutputType>WinExe</OutputType>` e adicionar `<Reference Include="System.Windows.Forms" />` e `<Reference Include="System.Drawing" />`.
7.  **`../../src/TecnicoBrasfort/app.manifest`** (`Modify`)
    *   **Type / Scope:** Manifesto Windows UAC e DPI
    *   **Proposed Changes:** Adicionar `<application xmlns="urn:schemas-microsoft-com:asm.v3"><windowsSettings><dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true</dpiAware></windowsSettings></application>` preservando `requireAdministrator`.

#### Camada `Core/` (`src/TecnicoBrasfort/Core/`)

8.  **`../../src/TecnicoBrasfort/Core/Models.cs`** (`Modify`)
    *   **Type / Scope:** Contratos e DTOs (C# 5.0)
    *   **Proposed Changes:** Adicionar propriedades em `AppConfig` (`bool RequireAccessPassword`, `string AccessSaltBase64`, `string AccessHashBase64`, `int AccessIterations`), `bool Cancelled` em `ProcessResult`, e criar os DTOs: `ConfigLoadResult` (`Config`, `FileFound`, `ParseSucceeded`, `ErrorMessage`), `ActionDefinition` (`Id`, `Name`, `Category`, `Description`, `CommandText`, `IsNativeApiEquivalent`, `IsBatchable`, `IsDestructive`, `DropsRemoteAccess`, `RequiresReboot`, `EstimatedDuration`), `ComboDefinition` (`Id`, `Name`, `Description`, `ActionIds`), `ActionExecutionResult` (`ActionId`, `ActionName`, `ExitCode`, `Success`, `Cancelled`, `RebootRequired`, `Duration`, `Summary`) e `BatchExecutionReport` (`StartedAt`, `FinishedAt`, `Results`, `RebootRequired`, `TicketSummaryText`, `SavedSummaryPath`).
9.  **`../../src/TecnicoBrasfort/Core/IExecutionObserver.cs`** (`Create`)
    *   **Type / Scope:** Observador de Saída e Progresso
    *   **Proposed Changes:** Definir `void OnOutput(string line)`, `void OnError(string line)`, `void OnStepStarted(int stepIndex, int totalSteps, ActionDefinition action)` e `void OnStepCompleted(int stepIndex, int totalSteps, ActionExecutionResult result)`, além da classe `NullExecutionObserver`.
10. **`../../src/TecnicoBrasfort/Core/ConfigLoader.cs`** (`Modify`)
    *   **Type / Scope:** Carregador de Configuração
    *   **Proposed Changes:** Adicionar `public static ConfigLoadResult LoadWithStatus(IHostEnvironment host, string baseDirectory)` mantendo `Load(...)` e `ParseJson(...)` para suportar a política fail-closed no `AccessGate`.
11. **`../../src/TecnicoBrasfort/Core/AccessGate.cs`** (`Create`)
    *   **Type / Scope:** Controle de Acesso Fail-Closed
    *   **Proposed Changes:** Implementar `bool IsConfigurationValid(ConfigLoadResult loadResult, out string error)` (bloqueando se `RequireAccessPassword == true` e `config.json` ausente, inválido ou sem hash), `bool VerifyPassword(string password, AppConfig config)` via `Rfc2898DeriveBytes(..., HashAlgorithmName.SHA256)` com comparação em tempo constante (`FixedTimeEquals`), e `static void GenerateHash(string password, int iterations, out string saltBase64, out string hashBase64)`.
12. **`../../src/TecnicoBrasfort/Core/IProcessRunner.cs`** (`Modify`)
    *   **Type / Scope:** Interface de Execução de Processos
    *   **Proposed Changes:** Adicionar parâmetro `CancellationToken cancellationToken` em `Run(...)` (mantendo compatibilidade para chamadas sem cancelamento via sobrecarga ou `CancellationToken.None`).
13. **`../../src/TecnicoBrasfort/Core/ProcessRunner.cs`** (`Modify`)
    *   **Type / Scope:** Executor de Processos com Cancelamento
    *   **Proposed Changes:** Implementar cancelamento cooperativo em loop `WaitForExit(250)` verificando `cancellationToken.IsCancellationRequested`, encerrando o processo filho (`Kill()` / `taskkill /T /F /PID`) e retornando `ProcessResult.Cancelled = true`.
14. **`../../src/TecnicoBrasfort/Core/IHostEnvironment.cs`** (`Modify`)
    *   **Type / Scope:** Interface de Ambiente do Host
    *   **Proposed Changes:** Adicionar `bool HasPendingSystemReboot()` e `void WriteAllText(string path, string content)`.
15. **`../../src/TecnicoBrasfort/Core/HostEnvironmentAdapter.cs`** (`Modify`)
    *   **Type / Scope:** Implementação Real de `IHostEnvironment`
    *   **Proposed Changes:** Implementar `HasPendingSystemReboot()` consultando `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending` e `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired`, além de `WriteAllText`.
16. **`../../src/TecnicoBrasfort/Core/AuditLogger.cs`** (`Modify`)
    *   **Type / Scope:** Logger Dual Thread-Safe e Fechamento
    *   **Proposed Changes:** Proteger gravações com `lock (_syncLock)`, substituir `Console.WriteLine` por `IExecutionObserver` opcional e adicionar `string SaveTicketSummary(string summaryText, DateTime timestamp)` gravando `Fechamento_<HOSTNAME>_<YYYY-MM-DD>_<HHmmss>.txt` em `ProgramData` e `Public\Desktop` (com falha não bloqueante).
17. **`../../src/TecnicoBrasfort/Core/ActionCatalog.cs`** (`Create`)
    *   **Type / Scope:** Catálogo de Ações, Combos e Ajuda `[?]`
    *   **Proposed Changes:** Centralizar as ações em lote (separando `disk_check_ro` e `disk_schedule_boot`), as 5 Ferramentas Rápidas (`net_connections`, `diag_resmon`, `drv_backup`, `drv_wu_settings`, `audit_logs`), descrições e comandos `[?]` (marcando `IsNativeApiEquivalent` onde aplicável) e os 5 combos (Combo 1: `maint_temp`, `maint_dism`, `maint_sfc`, `maint_winsxs`).
18. **`../../src/TecnicoBrasfort/Core/TicketSummaryBuilder.cs`** (`Create`)
    *   **Type / Scope:** Gerador de Fechamento de Chamado
    *   **Proposed Changes:** Expor `public static string Build(EnvironmentInfo env, BatchExecutionReport report)` formatando PC, usuário, data/hora, duração, lista de ações com `[OK]`/`[FALHA]`/`[CANCELADO]` e indicação objetiva de reinicialização necessária.
19. **`../../src/TecnicoBrasfort/Core/BatchExecutionEngine.cs`** (`Create`)
    *   **Type / Scope:** Motor de Execução em Fila
    *   **Proposed Changes:** Executar lista de `ActionDefinition` em sequência tolerante a falhas (registrando erros e avançando), propagar `CancellationToken`, agregar `RebootRequired` (ação marcada + `ExitCode == 3010` + `IHostEnvironment.HasPendingSystemReboot()`), gerar e salvar o fechamento de chamado via `AuditLogger.SaveTicketSummary`.

#### Refatoração dos 7 Módulos (`src/TecnicoBrasfort/Modules/`)

20. **`../../src/TecnicoBrasfort/Modules/MaintenanceModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Manutenção
    *   **Proposed Changes:** Substituir `Console.WriteLine` por `IExecutionObserver`, aceitar `CancellationToken` e retornar `ActionExecutionResult` (marcando `RebootRequired = true` em `CheckDiskC(true)` ou `ExitCode == 3010`).
21. **`../../src/TecnicoBrasfort/Modules/NetworkModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Rede
    *   **Proposed Changes:** Substituir `Console.WriteLine` por `IExecutionObserver`, aceitar `CancellationToken` e retornar `ActionExecutionResult` (`RebootRequired = true` em `ResetNetwork`).
22. **`../../src/TecnicoBrasfort/Modules/PrintingModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Impressão
    *   **Proposed Changes:** Substituir `Console.WriteLine` por `IExecutionObserver`, aceitar `CancellationToken` e retornar `ActionExecutionResult`.
23. **`../../src/TecnicoBrasfort/Modules/DiagnosticsModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Diagnóstico
    *   **Proposed Changes:** Substituir `Console.WriteLine` por `IExecutionObserver`, aceitar `CancellationToken` e retornar `ActionExecutionResult`.
24. **`../../src/TecnicoBrasfort/Modules/DriversUpdatesModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Drivers e Atualizações
    *   **Proposed Changes:** Substituir `Console.WriteLine` por `IExecutionObserver`, aceitar `CancellationToken` e retornar `ActionExecutionResult`.
25. **`../../src/TecnicoBrasfort/Modules/ActiveDirectoryModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo AD / GPO / Exchange
    *   **Proposed Changes:** Substituir `Console.WriteLine` por `IExecutionObserver`, aceitar `CancellationToken` e retornar `ActionExecutionResult`.
26. **`../../src/TecnicoBrasfort/Modules/AuditModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Auditoria
    *   **Proposed Changes:** Expor `IList<string> GetHostLogLines()` para visualização em janela na GUI sem `Console.ReadLine`.

#### Camada `UI/` WinForms e Ponto de Entrada (`src/TecnicoBrasfort/`)

27. **`../../src/TecnicoBrasfort/UI/ConsoleMenu.cs`** (`Delete`)
    *   **Type / Scope:** Remoção da CLI v1
    *   **Proposed Changes:** Excluir arquivo conforme decisão de migração integral para `/target:winexe`.
28. **`../../src/TecnicoBrasfort/UI/AccessGateDialog.cs`** (`Create`)
    *   **Type / Scope:** Diálogo de Autenticação
    *   **Proposed Changes:** Formulário modal solicitando a senha (`UseSystemPasswordChar = true`), até 3 tentativas e exibição clara de erro em falha ou bloqueio fail-closed.
29. **`../../src/TecnicoBrasfort/UI/ActionHelpDialog.cs`** (`Create`)
    *   **Type / Scope:** Modal do Botão `[?]`
    *   **Proposed Changes:** Exibir título da ação, descrição, impacto, tempo estimado, caixa somente-leitura com comando (direto ou equivalente) e botão **"Copiar comando"** (`Clipboard.SetText`).
30. **`../../src/TecnicoBrasfort/UI/BackgroundStatusBannerForm.cs`** (`Create`)
    *   **Type / Scope:** Banner Visual Segundo Plano + Bandeja
    *   **Proposed Changes:** Janela compacta `TopMost` no canto inferior direito (sem roubar foco, sem botão Cancelar exposto ao usuário final) exibindo mensagem *"Suporte TI Brasfort em andamento — Não desligue o computador"*, etapa atual e progresso, além de `NotifyIcon` na bandeja com `Dispose()` garantido e botão **"Expandir"**.
31. **`../../src/TecnicoBrasfort/UI/ExecutionProgressForm.cs`** (`Create`)
    *   **Type / Scope:** Modal de Progresso e Conclusão
    *   **Proposed Changes:** Exibir barra de progresso por etapa, cronômetro, log ao vivo (com autoscroll), botões **"Minimizar para Segundo Plano"** e **"Cancelar"** (com aviso extra ao cancelar durante DISM/SFC), e na conclusão exibir faixa de **Reinicialização Necessária**, caixa com o **Fechamento de Chamado**, botão **"Copiar fechamento"** e botão **"Abrir pasta de logs"**.
32. **`../../src/TecnicoBrasfort/UI/MainForm.cs`** (`Create`)
    *   **Type / Scope:** Janela Principal WinForms (3 Zonas)
    *   **Proposed Changes:** Renderizar Cabeçalho de Contexto, Barra dos 5 Combos + "Limpar seleção", Lista de Ações em Lote agrupadas por categoria com checkboxes + badges (`Remoto!`, `Reboot`) + botão `[?]`, seção separada de Ferramentas Rápidas (`ncpa.cpl`, `resmon.exe`, Backup de drivers, Windows Update settings, Ver logs) e confirmação pré-voo única antes de disparar a fila.
33. **`../../src/TecnicoBrasfort/Program.cs`** (`Modify`)
    *   **Type / Scope:** Ponto de Entrada WinForms
    *   **Proposed Changes:** Adicionar `[STAThread]`, `Application.EnableVisualStyles()`, handlers globais (`Application.ThreadException` + `UnhandledException`), `ConfigLoader.LoadWithStatus`, validação fail-closed via `AccessGate` + `AccessGateDialog` e inicialização de `MainForm`.

#### Testes Unitários Headless (`tests/TecnicoBrasfort.Tests/`)

34. **`../../tests/TecnicoBrasfort.Tests/TestRunner.cs`** (`Modify`)
    *   **Type / Scope:** Runner Nativo e Fakes
    *   **Proposed Changes:** Atualizar `FakeProcessRunner` (suporte a `CancellationToken`) e `FakeHostEnvironment` (`HasPendingSystemReboot`, `WriteAllText`), e registrar `V2CoreTests.Register(RunTest)`.
35. **`../../tests/TecnicoBrasfort.Tests/CoreTests.cs`** (`Modify`)
    *   **Type / Scope:** Testes de Infraestrutura v1
    *   **Proposed Changes:** Atualizar chamadas de `AuditLogger` caso necessário para o novo construtor com `IExecutionObserver`.
36. **`../../tests/TecnicoBrasfort.Tests/ModulesTests.cs`** (`Modify`)
    *   **Type / Scope:** Testes de Módulos
    *   **Proposed Changes:** Atualizar chamadas para `IExecutionObserver` e `CancellationToken`, validando `ActionExecutionResult` e `RebootRequired`.
37. **`../../tests/TecnicoBrasfort.Tests/V2CoreTests.cs`** (`Create`)
    *   **Type / Scope:** Testes Unitários da v2 (Headless)
    *   **Proposed Changes:** Cobrir `AccessGate` (hash PBKDF2 válido, senha errada, política fail-closed sem `config.json`), `ActionCatalog` (ordem do Combo 1 `Temp -> DISM -> SFC -> WinSxS`, presença de metadados `[?]` em todas as ações), `BatchExecutionEngine` (continuidade após erro parcial, cancelamento cooperativo, agregação de `RebootRequired`) e `TicketSummaryBuilder`.

### Verification Plan

> **Condição do Ambiente Atual:** Compilação direta via `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` (C# 5.0), sem `.NET SDK` instalado no host.

*   **Compilação e Testes Unitários Headless:**
    *   Executar `powershell -ExecutionPolicy Bypass -File scripts/build.ps1 -RunTests`.
    *   Confirmar compilação `/target:winexe` com `/warnaserror+` em C# 5.0, geração de `dist\TecnicoBrasfort.exe` (< 1 MB), `dist\SHA256SUMS.txt` e execução de `dist\TecnicoBrasfort.Tests.exe` com exit code `0`.
*   **Validação de Hash e Governança (`AGENTS.md` Seção 13):**
    *   Testar `scripts/New-AccessPasswordHash.ps1` validando que o hash gerado autentica no `AccessGate`.
    *   Confirmar zero senhas em texto claro ou dados internos no repositório e em `config.example.json`.
    *   Executar `graphify update .` mantendo `graphify-out/` sincronizado e validar branch/commits Git.
*   **Validação Manual da Interface GUI em Estação/VM:**
    *   Testar abertura via UNC com `config.json` válido (autenticação por senha) e sem `config.json` (bloqueio fail-closed), uso do botão `[?]` + "Copiar comando", execução do Combo 1 em segundo plano com banner visual visível ao usuário final, cancelamento de etapa, aviso de reinicialização e cópia do resumo de fechamento de chamado.

--------------------------------------------------------------------------------

*Drafted with EGM (Elephant-Goldfish Model)*
