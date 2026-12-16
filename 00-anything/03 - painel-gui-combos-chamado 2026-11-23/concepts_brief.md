# Tecnico Brasfort v2 — Painel GUI WinForms, Combos, Segundo Plano, Controle de Acesso e Fechamento de Chamado

* **Author:** Renato França
* **Date:** 2026-11-23

## Overview

A versão 2 do **Tecnico Brasfort** evolui o executável CLI atual (`v1`) para uma aplicação desktop nativa em **Windows Forms (WinForms)** sobre **C# 5.0 / .NET Framework 4.8** (`/target:winexe`, mantendo binário único abaixo de 1 MB, zero NuGet em runtime e compilação via `csc.exe` v4.0.30319).

A interface gráfica traz seleção múltipla livre por checkboxes, 5 combos pré-montados para rotinas recorrentes, atalhos separados para ferramentas externas do Windows, botão `[?]` em cada opção (explicando o que faz e exibindo o comando CMD/PowerShell copiável), execução em fila tolerante a falhas com modal de progresso e modo em segundo plano visível ao usuário final, aviso final de necessidade de reinicialização, controle de acesso configurável para uso em pasta de rede e geração automática de resumo de fechamento de chamado.

---

## Analysis

A revisão multi-perspectiva (6 lentes) sobre o código existente da `v1` e os requisitos da `v2` identificou cinco pontos técnicos principais:

### 1. Ordem Técnica do Combo 1 ("Limpeza Lógica / Travamentos")
* A sequência inicial proposta (`Temp -> WinSxS -> SFC -> DISM /RestoreHealth`) executa o SFC antes do reparo de imagem. Pela arquitetura do Windows Servicing, o `SFC /scannow` consulta a loja de componentes WinSxS para restaurar arquivos corrompidos.
* **Correção:** Executar **`Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS (/StartComponentCleanup)`**, reparando a imagem primeiro, validando os arquivos do sistema em seguida e limpando componentes antigos por último.

### 2. Execução em Fila e Modo Segundo Plano Visível ao Usuário
* **Eliminação de prompts no meio da fila:** Na `v1`, a opção `[5]` pergunta no meio se deve agendar `chkntfs /c C:`, e `[7]`/`[12]` pedem confirmação `[S/N]`. Em uma fila que pode rodar minimizada em segundo plano, não pode haver diálogo bloqueante no meio do processo.
  * **Solução:** Separar `[5]` em duas ações independentes (`Verificar disco C: (somente leitura)` e `Agendar reparo de disco C: no próximo boot`) e agrupar todas as confirmações de impacto (acesso remoto/reboot) em um único diálogo de pré-voo antes de iniciar a fila.
* **Cancelamento e proteção ao usuário final:** Adicionar suporte a cancelamento cooperativo em `IProcessRunner` (encerrando o processo filho e alertando caso ocorra durante `DISM`/`SFC`). No modo segundo plano, exibir uma janela flutuante compacta (`TopMost`, sem roubar foco) informando *"Suporte TI Brasfort em andamento — Não desligue o computador"*, barra de progresso e etapa atual, sem botão "Cancelar" exposto diretamente ao usuário final, acompanhada de `NotifyIcon` na bandeja (com `Dispose()` garantido no fechamento).
* **Indicador de reinicialização necessária:** Combinar três sinais objetivos ao final da fila: (1) execução de ações que exigem reboot (`Reset de Rede`, `Agendar reparo disco C:`), (2) código de retorno `3010` (`ERROR_SUCCESS_REBOOT_REQUIRED`) e (3) verificação de chaves de registro de reboot pendente (`CBS\RebootPending` e `WindowsUpdate\Auto Update\RebootRequired`).

### 3. Controle de Acesso para Pasta de Rede (Compatível com Zero Segredos do `AGENTS.md`)
* **Modelo de ameaças:** O manifesto `requireAdministrator` já bloqueia usuários comuns via UAC. Uma trava adicional na aplicação protege contra execução acidental ou uso indevido por terceiros que tenham admin local na estação, mas não substitui permissões NTFS na pasta compartilhada da rede.
* **Solução definida (Hash PBKDF2-SHA256 com salt em `config.json`):** O autor optou por uma senha única simples na abertura do painel, sem validação de grupo AD. Para cumprir a regra de **Zero Segredos** do `AGENTS.md`, a senha **nunca** entra em texto claro no código-fonte nem no Git: ela é armazenada localmente apenas como **hash PBKDF2-SHA256 com salt** dentro de `config.json` (gitignored) e validada com comparação em tempo constante.
* **Política Fail-Closed:** Quando o controle de acesso estiver habilitado, a ausência ou corrupção do `config.json` deve bloquear a abertura do painel (diferente do fallback aberto da `v1`). Um script auxiliar (`scripts/New-AccessPasswordHash.ps1`) permite ao líder de TI gerar o par `Salt + Hash` localmente.

### 4. Refatoração da `v1` para WinForms C# 5.0 sem `.resx`
* **Desacoplamento de `Console.WriteLine`:** Os módulos e o `AuditLogger` da `v1` usam `Console.WriteLine` diretamente. Na `v2`, devem receber um observador (`IExecutionObserver`) e retornar um DTO estruturado (`ActionExecutionResult` contendo sucesso, código de saída, cancelamento, duração e `RebootRequired`), além de proteger `AuditLogger.Log` com `lock` para evitar concorrência entre fila em segundo plano e ferramentas rápidas.
* **Requisitos WinForms em `csc.exe`:** Usar UI 100% em código C# 5.0 (`TableLayoutPanel`, `FlowLayoutPanel`, zero arquivos `.resx` que exigiriam `resgen.exe`), adicionar `[STAThread]` no `Program.Main` (obrigatório para `Clipboard.SetText` nos botões "Copiar comando" e "Copiar fechamento") e declarar `dpiAware` no `app.manifest` para telas com escala 125%/150%.
* **Testes headless mantidos:** A lógica nova (`ActionCatalog`, `BatchExecutionEngine`, `TicketSummaryBuilder`, `AccessGate`) reside em `Core/` desacoplada do WinForms, mantendo `scripts/build.ps1 -RunTests` executando 100% sem abrir janelas.

### 5. Fechamento de Chamado e Botão `[?]`
* **Fechamento automático em disco:** Como o técnico pode perder o acesso remoto durante um Reset de Rede ou fila longa, o resumo de fechamento de chamado (PC, usuário, ações executadas com `[OK]`/`[FALHA]`/`[CANCELADO]`, duração e necessidade de reinício) deve ser gravado automaticamente em disco ao final da fila junto aos logs, além de exibido na tela final com botão **"Copiar fechamento"**.
* **Ajuda `[?]` precisa:** Para ações que usam APIs nativas (.NET/WMI/COM/Registry) em vez de um comando externo direto, o modal `[?]` deve rotular o comando exibido como *"Comando equivalente para execução manual (o painel usa API nativa do Windows)"*.

---

## Goals vs. Non-Goals

* **In-Scope Goals:**
  * Interface gráfica desktop em WinForms C# 5.0 / `.NET Framework 4.8` (`/target:winexe`, arquivo único < 1 MB, zero NuGet em runtime).
  * Seleção múltipla livre por checkboxes + 5 combos pré-montados + seção separada de Ferramentas Rápidas (`ncpa.cpl`, `resmon.exe`, backup de drivers, Windows Update settings, ver logs).
  * Botão `[?]` em todas as ações com explicação clara, nível de impacto e comando copiável.
  * Fila tolerante a falhas com modal de progresso, cancelamento cooperativo, modo segundo plano com janela visual compacta para o usuário final e `NotifyIcon`, e indicador final de reinicialização necessária.
  * Resumo de fechamento de chamado salvo automaticamente junto aos logs e copiável com um clique.
  * Controle de acesso configurável via `config.json` sem segredos no código-fonte ou no Git.
* **Out-of-Scope Non-Goals:**
  * Senha fixa (hardcoded) no código-fonte ou no executável `.exe`.
  * Dependências NuGet em runtime, WPF/WinUI ou uso de arquivos `.resx`.
  * Integração direta com APIs de sistemas de chamados (entrega apenas texto pronto para cópia e arquivo local).

---

## Alternatives Weighed

* **Senha hardcoded no `.exe`:** Rejeitada pela análise técnica e pelo `AGENTS.md` (Seções 4 e 11 — Zero Segredos; facilmente extraível via `strings`/`ILSpy`).
* **Encerrar o processo principal ao fechar durante uma fila:** Rejeitada pela análise técnica (interromperia etapas seguintes, gravação de fechamento e aviso de reinício; substituída por modo segundo plano com banner visual compacto + `NotifyIcon`).
* **Validação por Grupo AD (ou modelo Híbrido AD + senha):** Rejeitada pelo autor: preferência por controle simples via senha única na abertura do painel (armazenada como hash PBKDF2-SHA256 com salt em `config.json`).
* **WPF / WinUI ou WinForms com `.resx`:** Rejeitada pela análise técnica por incompatibilidade com compilação direta via `csc.exe` v4.0.30319 sem `.NET SDK` / `msbuild` / `resgen.exe`.

---

## Key Decisions & Staging for Next Steps

Decisões fechadas pelo autor para seguir para `/egm-draft`:
1. **Controle de acesso (apenas senha via hash PBKDF2):** Tela de senha na abertura do painel validada contra **hash PBKDF2-SHA256 com salt** no `config.json` (gitignored, política **fail-closed** se `config.json` faltar/estiver inválido) + script `scripts/New-AccessPasswordHash.ps1` para geração local do hash (e recomendação de NTFS ACL na pasta da rede).
2. **Ordem do Combo 1 ("Limpeza Lógica / Travamentos"):** Confirmada a sequência **`Temp -> DISM /RestoreHealth -> SFC /scannow -> WinSxS`**.
3. **Substituição da CLI (`/target:winexe`):** Confirmado que a `v2` será 100% WinForms, removendo `ConsoleMenu.cs`.
4. **Separação da ação `[5]` (Disco C:):** Confirmada a divisão em duas opções independentes (`Verificar disco C: - somente leitura` e `Agendar reparo de disco C: no próximo boot`).
