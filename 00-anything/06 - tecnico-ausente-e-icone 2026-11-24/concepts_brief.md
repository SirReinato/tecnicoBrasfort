# Modo Técnico Ausente e Ícone Padrão do Projeto

* **Author:** Renato França
* **Date:** 2026-11-24

## Overview

Esta proposta reúne duas evoluções para o **Tecnico Brasfort** (aplicação portátil em C# 5.0 / .NET Framework 4.8 WinForms, compilada em executável único `/target:winexe`):

1. **Modo Técnico Ausente (`ExecutionProgressForm`):** adiciona um botão irreversível durante uma execução em andamento para ocultar e desvincular permanentemente o painel principal (`MainForm`). O objetivo é permitir que o técnico inicie os procedimentos em uma estação e saia para atender outra sala sem que o usuário final consiga retornar ao painel principal e disparar outras rotinas. O acompanhamento de progresso, o log em tempo real, o botão `Cancelar`, a opção `Minimizar para Segundo Plano` (sem reexibir o `MainForm` ao restaurar) e o resumo final (`Fechamento de Chamado`) permanecem inalterados; ao fechar a janela de execução (`X` ou botão `Fechar`) após a conclusão, todo o aplicativo é encerrado.
2. **Ícone Padrão do Projeto:** define e gera um arquivo `.ico` próprio com múltiplas resoluções (`16x16`, `32x32`, `48x48` e `256x256`) alinhado à paleta atual da interface (`#303841`, `#76ABAE`, `#FF5722`), embutido em `dist/TecnicoBrasfort.exe` via `/win32icon:` e `<ApplicationIcon>`, e aplicado de forma centralizada às 7 janelas WinForms do aplicativo (incluindo o visualizador ad-hoc de logs em `MainForm.OnViewLogsClick`) e ao `NotifyIcon`, com fallback seguro para `SystemIcons.Shield`.

## Analysis

A revisão multi-lente levantou seis pontos técnicos críticos que condicionam a implementação:

1. **Acoplamento de janela-proprietária e ciclo de vida (`MainForm.cs:616`, `Program.cs:135`):** hoje `MainForm` abre `ExecutionProgressForm` com `_activeProgressForm.Show(this)` e o loop de mensagens roda via `Application.Run(mainForm)`. Se o `MainForm` for fechado enquanto ainda for `Owner` da tela de execução, o WinForms fecha a tela de execução junto e aborta a fila. Se o `MainForm` for apenas ocultado mantendo o vínculo de `Owner`, o comportamento de `Alt+Tab` e da barra de tarefas fica inconsistente (janelas filhas podem sumir do `Alt+Tab`). Além disso, `MainForm.OnBackupDriversClick` (`MainForm.cs:684-700`) dispara `MessageBox.Show(this, ...)` em thread em segundo plano, podendo abrir pop-up ou roubar foco se o `MainForm` continuar vivo em memória.
2. **Colisão de layout na barra inferior (`ExecutionProgressForm.cs:69-70, 205-273`):** com `ClientSize` padrão de `800px`, restam apenas `58px` livres entre `_btnCancel` e `_btnCopySummary`; na largura mínima atual (`720px`), os botões já se sobrepõem em `38px`. Inserir um sexto botão na barra inferior causaria colisão imediata. A colocação recomendada é no canto superior direito de `pnlHeader` (ou em uma faixa compacta logo abaixo de `pnlHeader`), permitindo também transformar o botão em um selo visível de estado ativo após o clique, além de ampliar `MinimumSize.Width` (ex.: `780`) para eliminar a sobreposição existente.
3. **Transições de estado e casos de borda:**
   * Clicar no `X` ou `Alt+F4` durante a execução continua minimizando para `BackgroundStatusBannerForm` (`ExecutionProgressForm.cs:531-536`).
   * `RestoreFromBackground()` (incluindo a restauração automática em `OnBatchCompleted` na linha `403-406`) não pode chamar `_ownerForm.Show()` quando o modo Técnico Ausente estiver ativo.
   * Como a ação é irreversível na sessão, exige confirmação `Sim/Não` antes de ativar; após a conclusão da fila, o botão deve ser desabilitado junto com `_btnMinimizeBg` e `_btnCancel`, registrando no log `[MODO TECNICO AUSENTE] Painel principal ocultado permanentemente para esta sessao.`.
4. **Limites de segurança operacional:** o modo evita acesso oportunista ou acidental ao `MainForm` (combos, ações destrutivas e Ferramentas Rápidas), mas não cria um kiosk de sistema operacional. Por definição do escopo, `Cancelar` permanece habilitado e `Abrir pasta de logs` continua acessível (no Windows 10/11, `explorer.exe` delega ao shell não elevado do usuário).
5. **Carregamento de ícone, GDI, DPI e 7ª janela oculta:** além das 6 classes de formulário listadas no `AGENTS.md`, `MainForm.OnViewLogsClick` (`MainForm.cs:709`) instancia um `new Form()` ad-hoc para exibição de logs, e `ActionHelpDialog` e `BackgroundStatusBannerForm` ainda não definem `Form.Icon`. Chamar `Icon.ExtractAssociatedIcon` em cada janela alocaria múltiplos handles `HICON` nativos e faria leitura repetida em disco/rede (crítico quando executado via caminho UNC `\\servidor\...`). O método `Icon.Save()` do `.NET` grava apenas um frame; portanto, o `.ico` multi-resolução (`16/32/48/256`) precisa de cabeçalho ICO binário completo (gerado via `scripts/New-AppIcon.ps1` ou asset `src/TecnicoBrasfort/Assets/app.ico` versionado), consumido por um provedor único em `UI/AppIconProvider.cs`.
6. **Testabilidade headless e restrições do compilador:** extrair uma máquina de estados pura em `Core/UnattendedSessionState.cs` permite cobrir todas as transições no `V2CoreTests.cs` sem dependência de UI, enquanto `AppIconProvider` permanece em `UI/` para manter `TecnicoBrasfort.Tests.exe` 100% headless. O `csc.exe` v4.0.30319 suporta `/win32icon:` e `/resource:` nativamente, sem `.resx` e sem NuGet.

## Goals vs. Non-Goals

* **In-Scope Goals:**
  * Botão irreversível "Técnico Ausente" em `ExecutionProgressForm` com confirmação prévia, desvinculação/remoção definitiva do `MainForm` e encerramento completo do processo ao fechar a janela de execução após o término.
  * Preservação integral do fluxo de progresso, cancelamento, minimização para `BackgroundStatusBannerForm` + `NotifyIcon` (sem reexibir `MainForm`) e tela final de `Fechamento de Chamado`.
  * Ícone `.ico` próprio multi-resolução (`16x16`, `32x32`, `48x48`, `256x256`) alinhado à paleta (`#303841`, `#76ABAE`, `#FF5722`), embutido em `TecnicoBrasfort.exe` (`/win32icon:` + `<ApplicationIcon>`) e aplicado às 7 janelas WinForms e ao `NotifyIcon` com fallback para `SystemIcons.Shield`.
  * Conformidade estrita com C# 5.0 (`/warnaserror+`), zero `.resx`, zero NuGet, testes headless passando e atualização simultânea de `AGENTS.md`, `README.md` e `graphify-out/` em branch dedicada.
* **Out-of-Scope Non-Goals:**
  * Bloqueio de tela do Windows em modo kiosk, bloqueio do botão `Cancelar` ou bloqueio dos botões pós-execução (`Copiar fechamento`, `Abrir pasta de logs`).
  * Fluxo de reautenticação por senha para reverter o modo Técnico Ausente na mesma sessão.
  * Dependências de bibliotecas externas de imagem/ícones ou arquivos `.resx`.

## Alternatives Weighed

### Estratégia de ciclo de vida do `MainForm`
* **Opção A — Ocultar `MainForm` com desvinculação de `Owner`:** definir `Owner = null` e `ShowInTaskbar = true` na `ExecutionProgressForm`, ocultar `MainForm` (`Hide()`, `ShowInTaskbar = false`, `Enabled = false`) e fechá-lo no `FormClosed` da tela de execução. Mantém `Program.cs` quase intacto, mas deixa `MainForm` vivo em memória sujeito a callbacks assíncronos (como `OnBackupDriversClick`).
* **Opção B (Recomendada) — `SessionApplicationContext` com destruição imediata do `MainForm`:** introduzir um `ApplicationContext` enxuto em `Program.cs`. Ao ativar o modo Técnico Ausente, desvincular `Owner = null`, transferir `context.MainForm` para `ExecutionProgressForm`, desinscrever handlers e executar `mainForm.Close()` + `mainForm.Dispose()`. Elimina qualquer chance de `MainForm` reaparecer ou abrir diálogos residuais.

### Mecanismo de carregamento do ícone em runtime
* **Opção A — Apenas `/win32icon:` + `Icon.ExtractAssociatedIcon`:** embute o `.ico` apenas no cabeçalho PE e extrai em runtime com cache. Faz leitura inicial de disco/UNC e o `ExtractAssociatedIcon` retorna apenas o frame de `32x32` (perdendo nitidez em `16x16` na bandeja e barra de título).
* **Opção B (Recomendada) — `/win32icon:` + `/resource:` (stream embarcado em manifest resource):** embute o mesmo `app.ico` como ícone PE (`/win32icon:`) e como recurso binário bruto (`/resource:`, sem `.resx`), carregado via `GetManifestResourceStream` com fallback para `ExtractAssociatedIcon` e `SystemIcons.Shield`. Evita I/O de rede/UNC em runtime e preserva todas as resoluções para `dpiAware`.

### Posicionamento do botão na `ExecutionProgressForm`
* **Rejeitado (barra inferior):** espaço insuficiente (`58px` em `800px` de largura e sobreposição existente em `720px`).
* **Recomendado (cabeçalho `pnlHeader` ou faixa superior dedicada):** evita colisão e permite exibir o selo permanente de modo ativo sem comprometer a área de logs e fechamento.

## Key Decisions & Staging for Next Steps

Antes de avançar para o documento formal de design (`/egm-draft`), confirme os quatro pontos em aberto:

1. **Ciclo de vida do `MainForm`:** seguir com a **Opção B** (`SessionApplicationContext` destruindo `MainForm` imediatamente ao ativar o modo) ou manter a **Opção A** (`MainForm` oculto até o fim)?
2. **Carregamento do ícone:** seguir com a **Opção B** (`/win32icon:` + `/resource:` embarcado sem I/O UNC e preservando 4 resoluções) ou **Opção A** (`ExtractAssociatedIcon` apenas)?
3. **Posicionamento e confirmação do botão:** posicionar `"Técnico Ausente"` no topo (`pnlHeader` / faixa superior, virando selo de estado ativo) com confirmação `Sim/Não` antes de travar a sessão?
4. **7ª janela (`MainForm.OnViewLogsClick`):** aplicar também o ícone padrão no visualizador ad-hoc de logs?
