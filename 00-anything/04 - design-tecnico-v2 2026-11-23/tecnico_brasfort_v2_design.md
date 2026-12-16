# Tecnico Brasfort v2 — Painel GUI WinForms, Combos, Segundo Plano, Controle de Acesso e Fechamento de Chamado

*   **Author:** Renato França
*   **Status:** Approved
*   **Date:** 2026-11-23

--------------------------------------------------------------------------------

## Overview

A versão 2 do **Tecnico Brasfort** evolui o executável CLI atual (`v1`) para uma aplicação desktop nativa em **Windows Forms (WinForms)** sobre **C# 5.0 / .NET Framework 4.8** (binário único abaixo de 1 MB, zero pacotes NuGet em runtime, zero arquivos de recursos visuais externos e compilação direta via compilador nativo do Windows).

A interface gráfica oferece seleção múltipla livre por checkboxes, 5 combos pré-montados para rotinas recorrentes, atalhos separados para ferramentas externas do Windows, botão `[?]` em cada opção (explicando o que faz e exibindo o comando CMD/PowerShell copiável), execução em fila tolerante a falhas com modal de progresso e modo em segundo plano visível ao usuário final, aviso final de necessidade de reinicialização, controle de acesso por senha via hash PBKDF2-SHA256 com salt em `config.json` (cumprindo a regra de Zero Segredos do `AGENTS.md`) e geração automática de resumo de fechamento de chamado.

## The Problem

Embora a `v1` em console resolva a execução dos comandos Windows e AD com logs em `ProgramData`, o uso em campo revelou cinco limitações operacionais:

1.  **Execução unitária sem fila nem combos:** O técnico precisa selecionar uma opção por vez, aguardar a conclusão e acionar a próxima manualmente, aumentando o tempo de atendimento em rotinas compostas (como limpeza lógica contra travamentos).
2.  **Falta de transparência rápida sobre cada ação:** Ao treinar novos analistas ou decidir se vale rodar um comando em um cenário específico, o menu CLI não explica o que cada item faz nem fornece o comando CMD/PowerShell equivalente para uso avulso.
3.  **Janela de console bloqueante durante rotinas longas:** Ao rodar `DISM` ou `SFC`, o técnico precisa manter a janela de console aberta à frente do atendimento, sem um modo discreto em segundo plano que ainda sinalize ao usuário final que há manutenção ativa na máquina.
4.  **Ausência de trava de acesso na pasta compartilhada da rede:** Como o executável fica disponível na pasta de rede para os técnicos, é necessário exigir uma senha única de acesso validada localmente via hash na abertura do painel (sem expor segredos no código-fonte ou no repositório Git).
5.  **Falta de resumo consolidado para fechamento de chamado e reinício:** O técnico precisa ler o log técnico linha a linha para montar o texto de encerramento do ticket e verificar manualmente se alguma etapa executada exige reinicialização do computador.

## Goals

*   Entregar executável WinForms único (abaixo de 1 MB, C# 5.0 / `.NET Framework 4.8`, sem DLLs extras), compilado por `scripts/build.ps1` sem depender de `.NET SDK` instalado no host.
*   Desacoplar os módulos (`Modules/`) e o `AuditLogger` da saída em console por meio de um observador de execução (`IExecutionObserver`) e retorno estruturado (`ActionExecutionResult`), mantendo os testes unitários 100% headless (sem abrir janelas).
*   Disponibilizar seleção múltipla livre por checkboxes, 5 combos pré-montados e seção separada de Ferramentas Rápidas (`Abrir Conexões de Rede`, `Monitor de Recursos`, `Backup dos drivers`, `Configurações do Windows Update`, `Ver registro de ações deste PC`):
    *   **Combo 1 (`Limpeza Lógica / Travamentos`):** `Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS`.
    *   **Combo 2 (`Diagnóstico de Rede - Seguro para Remoto`):** `Informações de rede -> Limpar cache DNS -> Testes de conectividade`.
    *   **Combo 3 (`Reparo de Rede Completo - Presencial`):** `Reset de rede -> Testes de conectividade`.
    *   **Combo 4 (`Revisão AD / GPO / Exchange`):** `Atualizar GPO computador -> Relatório GPO computador -> Diagnóstico AD, Canal Seguro, Relógio e Exchange`.
    *   **Combo 5 (`Check-up Geral - Somente Leitura`):** `Informações do sistema -> Saúde do disco (SMART) -> Dispositivos com erro -> Testes de conectividade -> Diagnóstico AD/Exchange`.
*   Incluir botão `[?]` em todas as ações exibindo descrição clara, nível de impacto, tempo estimado e comando exato ou equivalente com cópia resiliente para a área de transferência.
*   Executar fila tolerante a falhas (em erro de uma etapa, registra e avança para a próxima) com confirmação pré-voo única para ações destrutivas/remotas, cancelamento cooperativo com encerramento da árvore de processos, modal de progresso, modo em segundo plano com banner visual compacto (sem roubar foco e protegido contra fechamento acidental pelo usuário final) + ícone na bandeja, e detecção consolidada de **Reinicialização Necessária**.
*   Proteger a abertura do painel por senha única validada contra hash PBKDF2-SHA256 com salt armazenado exclusivamente em `config.json` (política incondicionalmente **fail-closed** por padrão quando `config.json` faltar ou estiver inválido, zero segredos hardcoded no código ou no Git) + utilitário local de geração de hash.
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
*   **When:** O técnico aciona uma das Ferramentas Rápidas separadas (como `Abrir Conexões de Rede`, `Backup dos drivers` ou `Ver registro de ações deste PC`).
*   **Then:** A ferramenta rápida executa sem interferir na seleção de checkboxes nem na fila em lote (com execução assíncrona para operações demoradas como backup de drivers), e qualquer gravação no `AuditLogger` ocorre de forma sincronizada sem erro de concorrência em arquivo.

## Technical Plan (Architecture)

### Arquitetura e Fluxo de Dados (v2 WinForms)

```text
TecnicoBrasfort.exe (WinForms | RequireAdministrator + DPI Aware)
  │
  ▼
Program.cs (Tratamento global de exceções de UI e domínio)
  ├─► ConfigLoader (carrega config.json no startup; retorna status de integridade)
  ├─► AccessGate + AccessGateDialog (valida senha PBKDF2-SHA256; fail-closed por padrão se ausente/inválido)
  ├─► EnvironmentContext + AuditLogger (gravação sincronizada de logs e fechamentos em disco)
  └─► MainForm (3 zonas: Cabeçalho | 5 Combos + Limpar | Lista de Ações + [?] + Ferramentas Rápidas)
        │
        ├─► [?] ──► ActionHelpDialog (descrição, impacto, tempo estimado e cópia resiliente de comando)
        ├─► [Ferramentas Rápidas] ──► Execução independente (com worker thread para Backup de Drivers)
        └─► [Executar Selecionadas]
              └─► Confirmação Pré-Voo (se houver ação destrutiva/remota/reboot)
                    └─► ExecutionProgressForm (janela modeless; BatchExecutionEngine em thread worker)
                          ├─► [Minimizar] ──► BackgroundStatusBannerForm (TopMost sem foco) + NotifyIcon
                          └─► [Ao Concluir] ──► TicketSummaryBuilder (salva em disco + "Copiar fechamento" + Status Reboot)
```

### Componentes Principais da Camada `Core/`

1.  **`AccessGate` (Autenticação Fail-Closed):**
    *   A configuração em memória assume exigência de senha habilitada por padrão; se `config.json` estiver ausente, corrompido ou sem hash válido, a abertura do painel é bloqueada (a menos que um `config.json` íntegro desabilite explicitamente em ambiente de laboratório).
    *   Valida a senha digitada contra salt (>= 16 bytes) e hash PBKDF2-SHA256 (32 bytes, mínimo 100.000 iterações) com comparação em tempo constante. O utilitário de geração de hash reutiliza a mesma rotina compilada do `AccessGate` para garantir paridade criptográfica.
2.  **`ActionCatalog` (Fonte Única da Verdade):**
    *   Centraliza as 20 ações em lote (separando verificação de disco `C:` em leitura vs. agendamento no próximo boot), os 5 combos pré-montados, as 5 Ferramentas Rápidas e os metadados de ajuda `[?]` (diferenciando comando direto de comando equivalente quando a execução usa API nativa do Windows).
3.  **`BatchExecutionEngine` e `IExecutionObserver`:**
    *   Desacopla os módulos (`Modules/*`) e o `AuditLogger` da saída em console, redirecionando logs e eventos de progresso para o observador da UI (com marshal assíncrono seguro na thread gráfica) ou para fakes em memória nos testes unitários.
    *   Executa a fila selecionada em thread dedicada de forma tolerante a falhas (registra erro e avança para a próxima etapa) e propaga cancelamento cooperativo para os loops internos dos módulos e para o `ProcessRunner` (encerrando a árvore completa de processos filhos e alertando caso o cancelamento ocorra durante `DISM` ou `SFC`).
    *   Agrega o indicador **Reinicialização Necessária** combinando ações marcadas com exigência de reboot, código de saída `3010` e consulta 64-bit de chaves de reboot pendente no Registro do Windows.
4.  **`TicketSummaryBuilder` e `AuditLogger` (Thread-Safe):**
    *   Gera o resumo de **Fechamento de Chamado** (PC, usuário, data/hora, duração total, status `[OK]`/`[FALHA]`/`[CANCELADO]` de cada ação e indicação de reinício).
    *   Sincroniza gravações em arquivo para suportar uso concorrente com Ferramentas Rápidas e reutiliza o contrato existente de gravação em disco para salvar o fechamento automaticamente junto aos logs ao término da fila.

### Camada `UI/` (WinForms em Código C# 5.0 sem `.resx`)

*   Os 5 formulários (`AccessGateDialog`, `MainForm`, `ActionHelpDialog`, `ExecutionProgressForm`, `BackgroundStatusBannerForm`) são construídos em código C# 5.0 puro com layouts responsivos, sem `.resx` e com suporte a DPI corporativo.
*   A janela de progresso opera de forma não-modal controlada pelo `MainForm` para permitir alternar livremente para o banner flutuante compacto (`TopMost`, sem roubar foco e protegido contra fechamento acidental pelo usuário) + ícone na bandeja descartado adequadamente ao concluir, mantendo Ferramentas Rápidas acessíveis.
*   Botões de cópia utilizam retry seguro para evitar falhas transitórias de área de transferência em sessões remotas (RDP/AnyDesk).

### Build e Testes Headless

*   O script de build gera o executável GUI único abaixo de 1 MB e compila a suíte de testes unitários excluindo a camada de interface gráfica, mantendo todos os testes 100% headless.

## Alternatives Considered

### Alternative A: Senha fixa (hardcoded) no código-fonte ou no `.exe`

*   **Pros:** Nenhuma dependência de `config.json` para validar a entrada.
*   **Cons:** Viola as Seções 4 e 11 do `AGENTS.md` (Zero Segredos) e pode ser extraída em segundos por inspeção de strings ou decompiladores `.NET` (`ILSpy`/`dnSpy`).
*   **Reason for Rejection:** Rejeitada pela análise técnica e pelo `AGENTS.md`: risco de exposição direta de credenciais no repositório e no binário.

### Alternative B: Validação por Grupo do Active Directory (ou modelo Híbrido AD + senha)

*   **Pros:** Evita digitar senha após o UAC para contas de domínio no grupo de TI e permite revogação individual.
*   **Cons:** Adiciona lógica de consulta de grupos/SIDs e exige exceção para contas locais/LAPS fora do domínio.
*   **Reason for Rejection:** Rejeitada pelo autor: preferência por autenticação via senha única com hash PBKDF2-SHA256 no `config.json`.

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

*   **Segurança e Privacidade:** Zero senhas em texto claro no código-fonte, no `.exe` ou no Git; validação PBKDF2-SHA256 com salt (>= 16 bytes, >= 100.000 iterações) e comparação em tempo constante; política fail-closed incondicional por padrão quando `config.json` faltar ou estiver inválido.
*   **Desempenho e Responsividade:** Executável único abaixo de 1 MB; execução da fila em thread worker dedicada para manter a UI responsiva; suporte a `dpiAware` em monitores com escala 125%/150%.
*   **Resiliência e Rollback:** Escrita sincronizada no `AuditLogger`; persistência automática do resumo de fechamento antes da interação do técnico (resiliente a quedas de acesso remoto); rollback imediato substituindo o `.exe` pela versão `v1` anterior.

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
    *   **Proposed Changes:** Documentar o painel gráfico WinForms, a geração do hash de senha via `scripts/New-AccessPasswordHash.ps1`, a política fail-closed do `config.json`, recomendação operacional de ACL NTFS restrita na pasta da rede, o modo segundo plano e o resumo de fechamento de chamado.
3.  **`../../config.example.json`** (`Modify`)
    *   **Type / Scope:** Template de Configuração
    *   **Proposed Changes:** Adicionar `RequireAccessPassword` (`false` explícito apenas no template para laboratório/testes locais), `AccessSaltBase64` (`""`), `AccessHashBase64` (`""`) e `AccessIterations` (`100000`).
4.  **`../../scripts/build.ps1`** (`Modify`)
    *   **Type / Scope:** Script de Build e Testes Headless
    *   **Proposed Changes:** Alterar o executável principal para `/target:winexe`, adicionar `/r:System.Windows.Forms.dll` e `/r:System.Drawing.dll` em `$BclRefs`, e atualizar `$AppSourcesWithoutProgram` com o filtro exato `Where-Object { $_.Name -ne "Program.cs" -and $_.Directory.Name -ne "UI" }` na compilação de `dist\TecnicoBrasfort.Tests.exe` (mantendo os testes unitários 100% headless).
5.  **`../../scripts/New-AccessPasswordHash.ps1`** (`Create`)
    *   **Type / Scope:** Utilitário Local de Hash
    *   **Proposed Changes:** Script PowerShell interativo (`Read-Host -AsSecureString`) que verifica a presença de `dist\TecnicoBrasfort.exe` (executando `scripts/build.ps1` se ausente), carrega o assembly via `Add-Type -Path` e invoca diretamente `[TecnicoBrasfort.Core.AccessGate]::GenerateHash(...)`, imprimindo o bloco JSON (`RequireAccessPassword: true`, `AccessSaltBase64`, `AccessHashBase64`, `AccessIterations: 100000`) pronto para colar no `config.json`.
6.  **`../../src/TecnicoBrasfort/TecnicoBrasfort.csproj`** (`Modify`)
    *   **Type / Scope:** Projeto C# (`net48`, `WinExe`)
    *   **Proposed Changes:** Alterar `<OutputType>WinExe</OutputType>` e adicionar `<Reference Include="System.Windows.Forms" />` e `<Reference Include="System.Drawing" />`.
7.  **`../../src/TecnicoBrasfort/app.manifest`** (`Modify`)
    *   **Type / Scope:** Manifesto Windows UAC e DPI
    *   **Proposed Changes:** Adicionar `<application xmlns="urn:schemas-microsoft-com:asm.v3"><windowsSettings><dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true</dpiAware></windowsSettings></application>` preservando `requireAdministrator`.

#### Camada `Core/` (`src/TecnicoBrasfort/Core/`)

8.  **`../../src/TecnicoBrasfort/Core/Models.cs`** (`Modify`)
    *   **Type / Scope:** Contratos e DTOs (C# 5.0)
    *   **Proposed Changes:** Em `AppConfig`, adicionar `bool RequireAccessPassword` (inicializado como **`true`** por padrão no construtor para garantir fail-closed), `string AccessSaltBase64`, `string AccessHashBase64`, `int AccessIterations` (`100000`); adicionar `bool Cancelled` em `ProcessResult`; criar os DTOs: `ConfigLoadResult` (`Config`, `FileFound`, `ParseSucceeded`, `ErrorMessage`), `ActionDefinition` (`Id`, `Name`, `Category`, `Description`, `CommandText`, `IsNativeApiEquivalent`, `IsBatchable`, `IsDestructive`, `DropsRemoteAccess`, `RequiresReboot`, `EstimatedDuration`), `ComboDefinition` (`Id`, `Name`, `Description`, `ActionIds`), `ActionExecutionResult` (`ActionId`, `ActionName`, `ExitCode`, `Success`, `Cancelled`, `RebootRequired`, `Duration`, `Summary`) e `BatchExecutionReport` (`StartedAt`, `FinishedAt`, `Results`, `RebootRequired`, `TicketSummaryText`, `SavedSummaryPath`).
9.  **`../../src/TecnicoBrasfort/Core/IExecutionObserver.cs`** (`Create`)
    *   **Type / Scope:** Observador de Saída e Progresso
    *   **Proposed Changes:** Definir `void OnOutput(string line)`, `void OnError(string line)`, `void OnStepStarted(int stepIndex, int totalSteps, ActionDefinition action)` e `void OnStepCompleted(int stepIndex, int totalSteps, ActionExecutionResult result)`, além da classe `NullExecutionObserver` (`public static readonly NullExecutionObserver Instance`).
10. **`../../src/TecnicoBrasfort/Core/ConfigLoader.cs`** (`Modify`)
    *   **Type / Scope:** Carregador de Configuração
    *   **Proposed Changes:** Adicionar `public static ConfigLoadResult LoadWithStatus(IHostEnvironment host, string baseDirectory)` mantendo `Load(...)` e `ParseJson(...)` para suportar a política fail-closed no `AccessGate`.
11. **`../../src/TecnicoBrasfort/Core/AccessGate.cs`** (`Create`)
    *   **Type / Scope:** Controle de Acesso Fail-Closed
    *   **Proposed Changes:**
        *   `public static bool IsConfigurationValid(ConfigLoadResult loadResult, out string error)`: se `loadResult.Config.RequireAccessPassword` for `true` (padrão), bloqueia sempre que `!loadResult.FileFound`, `!loadResult.ParseSucceeded`, `AccessIterations < 100000`, `saltBytes.Length < 16` ou `hashBytes.Length != 32`.
        *   `public static bool VerifyPassword(string password, AppConfig config)`: converte `password` via `Encoding.UTF8.GetBytes(password)`, deriva 32 bytes com `new Rfc2898DeriveBytes(passwordBytes, saltBytes, config.AccessIterations, HashAlgorithmName.SHA256).GetBytes(32)` e compara usando método próprio `FixedTimeEquals(byte[] a, byte[] b)` implementado em C# 5.0 via acumulador XOR (`[MethodImpl(MethodImplOptions.NoInlining | MethodImplOptions.NoOptimization)]`), pois `CryptographicOperations.FixedTimeEquals` não existe no `.NET Framework 4.8`.
        *   `public static void GenerateHash(string password, int iterations, out string saltBase64, out string hashBase64)`: gera salt de 16 bytes via `RNGCryptoServiceProvider` e deriva 32 bytes com o mesmo construtor PBKDF2-SHA256.
12. **`../../src/TecnicoBrasfort/Core/IProcessRunner.cs`** (`Modify`)
    *   **Type / Scope:** Interface de Execução de Processos
    *   **Proposed Changes:** Manter sobrecarga de 6 parâmetros da `v1` e adicionar sobrecarga com `CancellationToken cancellationToken` em `Run(...)`.
13. **`../../src/TecnicoBrasfort/Core/ProcessRunner.cs`** (`Modify`)
    *   **Type / Scope:** Executor de Processos com Cancelamento de Árvore
    *   **Proposed Changes:** Implementar cancelamento cooperativo em loop `process.WaitForExit(250)` verificando `cancellationToken.IsCancellationRequested`; em cancelamento ou timeout, encerrar toda a árvore de processos via `taskkill.exe /F /T /PID <pid>` antes do fallback `process.Kill()`, chamar `CancelOutputRead()`/`CancelErrorRead()` e retornar `ProcessResult.Cancelled = true`. No término normal do processo, chamar `process.WaitForExit()` sem argumentos antes de aguardar os handles para drenar completamente os buffers assíncronos.
14. **`../../src/TecnicoBrasfort/Core/IHostEnvironment.cs`** (`Modify`)
    *   **Type / Scope:** Interface de Ambiente do Host
    *   **Proposed Changes:** Adicionar `bool HasPendingSystemReboot()` (reutilizando o `AppendAllText` já existente para gravar arquivos de fechamento).
15. **`../../src/TecnicoBrasfort/Core/HostEnvironmentAdapter.cs`** (`Modify`)
    *   **Type / Scope:** Implementação Real de `IHostEnvironment`
    *   **Proposed Changes:** Implementar `HasPendingSystemReboot()` abrindo `RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, RegistryView.Registry64)` (com fallback para `RegistryView.Default`) e verificando `SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending` e `SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired`.
16. **`../../src/TecnicoBrasfort/Core/AuditLogger.cs`** (`Modify`)
    *   **Type / Scope:** Logger Dual Thread-Safe e Fechamento
    *   **Proposed Changes:** Proteger todas as gravações com `lock (_syncLock)`, manter os dois construtores existentes da `v1` intactos (expondo propriedade/setter opcional para `IExecutionObserver` com default `NullExecutionObserver.Instance`, eliminando `Console.WriteLine` direto) e adicionar `public string SaveTicketSummary(string summaryText, DateTime timestamp)` reutilizando `_host.AppendAllText(...)` para gravar `Fechamento_<HOSTNAME>_<YYYY-MM-DD>_<HHmmss>.txt` em `ProgramData` e `Public\Desktop` (com falha não bloqueante).
17. **`../../src/TecnicoBrasfort/Core/ActionCatalog.cs`** (`Create`)
    *   **Type / Scope:** Catálogo de Ações, Combos e Ajuda `[?]`
    *   **Proposed Changes:** Centralizar:
        *   **20 Ações em Lote:** `maint_temp`, `maint_winsxs`, `maint_sfc`, `maint_dism`, `disk_check_ro`, `disk_schedule_boot`, `maint_disk_health`, `net_reset`, `net_info`, `net_connectivity`, `net_flush_dns`, `print_clear_queue`, `print_list`, `diag_sysinfo`, `diag_processes`, `drv_errors`, `drv_search_updates`, `ad_gpupdate`, `ad_gpresult`, `ad_diagnostics`.
        *   **5 Ferramentas Rápidas (fora da fila):** `net_connections`, `diag_resmon`, `drv_backup`, `drv_wu_settings`, `audit_logs`.
        *   **5 Combos Pré-Montados:**
            *   `combo_limpeza` (*Limpeza Lógica / Travamentos*): `maint_temp`, `maint_dism`, `maint_sfc`, `maint_winsxs`
            *   `combo_rede_remoto` (*Diagnóstico de Rede - Seguro para Remoto*): `net_info`, `net_flush_dns`, `net_connectivity`
            *   `combo_rede_completo` (*Reparo de Rede Completo - Presencial*): `net_reset`, `net_connectivity`
            *   `combo_ad_exchange` (*Revisão AD / GPO / Exchange*): `ad_gpupdate`, `ad_gpresult`, `ad_diagnostics`
            *   `combo_checkup` (*Check-up Geral - Somente Leitura*): `diag_sysinfo`, `maint_disk_health`, `drv_errors`, `net_connectivity`, `ad_diagnostics`
        *   Metadados `[?]` de todas as ações (marcando `IsNativeApiEquivalent` onde aplicável).
18. **`../../src/TecnicoBrasfort/Core/TicketSummaryBuilder.cs`** (`Create`)
    *   **Type / Scope:** Gerador de Fechamento de Chamado
    *   **Proposed Changes:** Expor `public static string Build(EnvironmentInfo env, BatchExecutionReport report)` formatando PC, usuário, data/hora, duração, lista de ações com `[OK]`/`[FALHA]`/`[CANCELADO]` e indicação objetiva de reinicialização necessária.
19. **`../../src/TecnicoBrasfort/Core/BatchExecutionEngine.cs`** (`Create`)
    *   **Type / Scope:** Motor de Execução em Fila
    *   **Proposed Changes:** Receber os 7 módulos, `IHostEnvironment`, `EnvironmentInfo` e `AuditLogger`; expor `public BatchExecutionReport Execute(IList<ActionDefinition> actions, IExecutionObserver observer, CancellationToken cancellationToken)` despachando cada `ActionId` em sequência tolerante a falhas, agregando `RebootRequired` (ação marcada + `ExitCode == 3010` + `HasPendingSystemReboot()`), gerando e salvando o resumo via `TicketSummaryBuilder` + `AuditLogger.SaveTicketSummary`.

#### Refatoração dos 7 Módulos (`src/TecnicoBrasfort/Modules/`)

20. **`../../src/TecnicoBrasfort/Modules/MaintenanceModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Manutenção
    *   **Proposed Changes:** Preservar sobrecargas da `v1` (delegando para `NullExecutionObserver.Instance` e `CancellationToken.None`) e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult`; verificar `cancellationToken.IsCancellationRequested` no loop de arquivos de `CleanTempFiles` e marcar `RebootRequired = true` em `CheckDiskC(true)` ou `ExitCode == 3010`.
21. **`../../src/TecnicoBrasfort/Modules/NetworkModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Rede
    *   **Proposed Changes:** Preservar sobrecargas da `v1` e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult`; verificar `cancellationToken.IsCancellationRequested` entre subcomandos de `ResetNetwork` e entre testes de `RunConnectivityTests`; passar `IExecutionObserver` para `TestPing` e `TestTcpPort`; marcar `RebootRequired = true` em `ResetNetwork`.
22. **`../../src/TecnicoBrasfort/Modules/PrintingModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Impressão
    *   **Proposed Changes:** Preservar sobrecargas da `v1` e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult`.
23. **`../../src/TecnicoBrasfort/Modules/DiagnosticsModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Diagnóstico
    *   **Proposed Changes:** Preservar sobrecargas da `v1` e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult` (com `openResourceMonitor = false` no modo em lote).
24. **`../../src/TecnicoBrasfort/Modules/DriversUpdatesModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Drivers e Atualizações
    *   **Proposed Changes:** Preservar sobrecargas da `v1` e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult`; em `SearchPendingUpdates`, checar `cancellationToken.IsCancellationRequested` no loop de espera COM, passar `IExecutionObserver` para `ExecuteComUpdateSearch` e remover `\r` da saída de progresso.
25. **`../../src/TecnicoBrasfort/Modules/ActiveDirectoryModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo AD / GPO / Exchange
    *   **Proposed Changes:** Preservar sobrecargas da `v1` e adicionar sobrecargas com `(IExecutionObserver observer, CancellationToken cancellationToken)` retornando `ActionExecutionResult`; checar `cancellationToken.IsCancellationRequested` entre as 4 etapas de `RunDomainAndExchangeDiagnostics` e passar `IExecutionObserver` para `CheckExchangeHttps`.
26. **`../../src/TecnicoBrasfort/Modules/AuditModule.cs`** (`Modify`)
    *   **Type / Scope:** Módulo de Auditoria
    *   **Proposed Changes:** Expor `public IList<string> GetHostLogLines()` para visualização em janela na GUI sem `Console.ReadLine`.

#### Camada `UI/` WinForms e Ponto de Entrada (`src/TecnicoBrasfort/`)

27. **`../../src/TecnicoBrasfort/UI/ConsoleMenu.cs`** (`Delete`)
    *   **Type / Scope:** Remoção da CLI v1
    *   **Proposed Changes:** Excluir arquivo conforme decisão de migração integral para `/target:winexe`.
28. **`../../src/TecnicoBrasfort/UI/AccessGateDialog.cs`** (`Create`)
    *   **Type / Scope:** Diálogo de Autenticação
    *   **Proposed Changes:** Formulário modal em código C# 5.0 solicitando a senha (`UseSystemPasswordChar = true`), até 3 tentativas e exibição clara de erro em falha ou bloqueio fail-closed.
29. **`../../src/TecnicoBrasfort/UI/ActionHelpDialog.cs`** (`Create`)
    *   **Type / Scope:** Modal do Botão `[?]`
    *   **Proposed Changes:** Exibir título da ação, descrição, impacto, tempo estimado, caixa somente-leitura com comando (direto ou equivalente) e botão **"Copiar comando"** usando `Clipboard.SetDataObject(text, true, 5, 100)` dentro de `try/catch (ExternalException)`.
30. **`../../src/TecnicoBrasfort/UI/BackgroundStatusBannerForm.cs`** (`Create`)
    *   **Type / Scope:** Banner Visual Segundo Plano + Bandeja
    *   **Proposed Changes:** Janela compacta no canto inferior direito sobrescrevendo `ShowWithoutActivation { get { return true; } }` com `TopMost = true`, bloqueando `CloseReason.UserClosing` (`Alt+F4`) enquanto a fila estiver ativa (sem botão Cancelar exposto ao usuário final), exibindo *"Suporte TI Brasfort em andamento — Não desligue o computador"*, etapa atual e progresso, além de `NotifyIcon` (`SystemIcons.Shield`) na bandeja com `notifyIcon.Visible = false` antes de `Dispose()` e botão **"Expandir"**.
31. **`../../src/TecnicoBrasfort/UI/ExecutionProgressForm.cs`** (`Create`)
    *   **Type / Scope:** Modal de Progresso e Conclusão (Modeless `Show(this)`)
    *   **Proposed Changes:** Exibir de forma não-modal (`Show(owner)`) para permitir `Hide()` seguro ao minimizar para o `BackgroundStatusBannerForm`; marshal assíncrono de eventos via `BeginInvoke` protegido por `if (IsDisposed || !IsHandleCreated) return;`; barra de progresso por etapa, cronômetro, log ao vivo (com autoscroll), botões **"Minimizar para Segundo Plano"** e **"Cancelar"** (com aviso extra ao cancelar durante DISM/SFC), e na conclusão exibir faixa de **Reinicialização Necessária**, caixa com o **Fechamento de Chamado**, botão **"Copiar fechamento"** (com `Clipboard.SetDataObject` + retry) e botão **"Abrir pasta de logs"**.
32. **`../../src/TecnicoBrasfort/UI/MainForm.cs`** (`Create`)
    *   **Type / Scope:** Janela Principal WinForms (3 Zonas)
    *   **Proposed Changes:** Renderizar Cabeçalho de Contexto, Barra dos 5 Combos + "Limpar seleção", Lista de Ações em Lote agrupadas por categoria com checkboxes + badges (`Remoto!`, `Reboot`) + botão `[?]`, seção separada de Ferramentas Rápidas (`Abrir Conexões de Rede`, `Monitor de Recursos`, `Backup dos drivers` em worker thread, `Windows Update`, `Ver registro de ações deste PC`), confirmação pré-voo única antes de disparar a fila e bloqueio apenas de novo disparo de fila enquanto uma execução estiver ativa.
33. **`../../src/TecnicoBrasfort/Program.cs`** (`Modify`)
    *   **Type / Scope:** Ponto de Entrada WinForms
    *   **Proposed Changes:** Adicionar `[STAThread]`, `Application.EnableVisualStyles()`, handlers globais (`Application.ThreadException` + `UnhandledException`), `ConfigLoader.LoadWithStatus`, validação fail-closed via `AccessGate` + `AccessGateDialog` e `Application.Run(new MainForm(...))`.

#### Testes Unitários Headless (`tests/TecnicoBrasfort.Tests/`)

34. **`../../tests/TecnicoBrasfort.Tests/TestRunner.cs`** (`Modify`)
    *   **Type / Scope:** Runner Nativo e Fakes
    *   **Proposed Changes:** Atualizar `FakeProcessRunner` (suporte à sobrecarga com `CancellationToken`) e `FakeHostEnvironment` (`HasPendingSystemReboot`), e registrar `V2CoreTests.Register(RunTest)`.
35. **`../../tests/TecnicoBrasfort.Tests/CoreTests.cs`** (`Modify`)
    *   **Type / Scope:** Testes de Infraestrutura
    *   **Proposed Changes:** Manter testes existentes da `v1` intactos e adicionar testes cobrindo `AuditLogger.SaveTicketSummary` e encaminhamento de mensagens para `IExecutionObserver`.
36. **`../../tests/TecnicoBrasfort.Tests/ModulesTests.cs`** (`Modify`)
    *   **Type / Scope:** Testes de Módulos
    *   **Proposed Changes:** Manter compatibilidade dos testes da `v1` e validar `ActionExecutionResult` e `RebootRequired` nas novas sobrecargas com `IExecutionObserver` e `CancellationToken`.
37. **`../../tests/TecnicoBrasfort.Tests/V2CoreTests.cs`** (`Create`)
    *   **Type / Scope:** Testes Unitários da v2 (Headless)
    *   **Proposed Changes:** Cobrir `AccessGate` (hash PBKDF2-SHA256 válido, senha errada, `FixedTimeEquals`, política fail-closed sem `config.json`), `ActionCatalog` (ordem do Combo 1 `Temp -> DISM -> SFC -> WinSxS`, presença dos 5 combos e metadados `[?]` em todas as ações), `BatchExecutionEngine` (continuidade após erro parcial, cancelamento cooperativo, agregação de `RebootRequired`) e `TicketSummaryBuilder`.

### Verification Plan

> **Condição do Ambiente Atual:** Compilação direta via `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe` (C# 5.0), sem `.NET SDK` instalado no host.

*   **Compilação e Testes Unitários Headless:**
    *   Executar `powershell -ExecutionPolicy Bypass -File scripts/build.ps1 -RunTests`.
    *   Confirmar compilação `/target:winexe` com `/warnaserror+` em C# 5.0, geração de `dist/TecnicoBrasfort.exe` (< 1 MB), `dist/SHA256SUMS.txt` e execução de `dist/TecnicoBrasfort.Tests.exe` com exit code `0`.
*   **Validação de Hash e Governança (`AGENTS.md` Seção 13):**
    *   Testar `scripts/New-AccessPasswordHash.ps1` validando que o hash gerado via `AccessGate.GenerateHash` autentica corretamente no `AccessGate`.
    *   Confirmar zero senhas em texto claro ou dados internos no repositório e em `config.example.json`.
    *   Executar `npx graphify` (ou `graphify update .`) mantendo `graphify-out/` sincronizado e validar branch/commits Git.
*   **Validação Manual da Interface GUI em Estação/VM:**
    *   Testar abertura via UNC com `config.json` válido (autenticação por senha) e sem `config.json` (bloqueio fail-closed), uso do botão `[?]` + "Copiar comando", execução do Combo 1 em segundo plano com banner visual visível ao usuário final, cancelamento de etapa, aviso de reinicialização e cópia do resumo de fechamento de chamado.

--------------------------------------------------------------------------------

*Drafted with EGM (Elephant-Goldfish Model)*