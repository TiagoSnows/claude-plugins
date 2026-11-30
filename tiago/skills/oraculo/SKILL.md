---
name: oraculo
description: Fluxo de TDD com oráculo independente, só quando o usuário digita /tiago:oraculo. Um subagente (test-oracle) escreve os testes de aceite ou de reprodução a partir da spec, o usuário aprova as asserções, os testes ficam travados por hook e a implementação segue até o check do projeto ficar verde.
disable-model-invocation: true
hooks:
  PreToolUse:
    - matcher: "Edit|Write|NotebookEdit"
      hooks:
        - type: command
          command: node
          args: ["${CLAUDE_PLUGIN_ROOT}/hooks/oracle/guard.mjs"]
          timeout: 10
  PostToolUse:
    - matcher: "Edit|Write"
      hooks:
        - type: command
          command: node
          args: ["${CLAUDE_PLUGIN_ROOT}/hooks/oracle/detector.mjs"]
          timeout: 10
---

# Oráculo de testes

Quem implementa não escreve os testes que julgam o próprio trabalho. Testes gerados depois do código, no mesmo contexto, herdam os bugs dele. Testes escritos da spec em contexto separado e aprovados pelo usuário são o oráculo.

Este fluxo só existe quando o usuário digita `/tiago:oraculo`. Os dois hooks dele (a trava, que nega edição de teste, e o detector de atalhos que burlam checks) são registrados nessa hora e valem até o fim desta sessão. Nenhum dos dois roda teste. Em outra sessão, nada do oráculo roda até o usuário chamar `/tiago:oraculo` de novo.

CLI do fluxo: `node "${CLAUDE_PLUGIN_ROOT}/hooks/oracle/oracle.mjs" <comando> --dir "<raiz do projeto>"`
Comandos: `status`, `red`, `lock`, `relock`, `unlock`, `restore`, `check`, `init-check "<comando>"`.

Antes do primeiro comando, descubra a raiz do projeto em que vai trabalhar: a pasta do repositório git ou, sem git, a pasta com os arquivos do projeto (README, package.json, pyproject.toml, CLAUDE.md). Passe `--dir` com ela em todos os comandos. Não confie na pasta em que a sessão abriu, que pode só agrupar vários projetos. `red`, `lock` e `init-check` recusam começar dentro de outro fluxo ou numa pasta que só agrupa projetos: leia a mensagem, mostre ao usuário e rode de novo na pasta certa. Use `--force` só se o usuário confirmar que aquela pasta é o projeto.

## 1. Critérios de aceite

- Bug: o relato do bug (o que acontece, o que deveria acontecer, como reproduzir) é a spec.
- Feature: a spec precisa terminar em critérios verificáveis (entrada → resultado esperado). Se faltarem, proponha os critérios ao usuário e confirme antes de seguir.
- Se o diff cabe numa frase, diga ao usuário que o fluxo é desproporcional e só siga se ele confirmar.

## 2. Check do projeto

- Rode `status`. Se ele mostrar uma fase (`red` ou `locked`) que sobrou de um fluxo antigo, pergunte ao usuário se retoma esse fluxo ou se encerra com `unlock` antes de começar o novo.
- Se não houver check configurado, descubra o comando que roda testes, tipos e lint do projeto (scripts do package.json, pyproject, Makefile) e mostre ao usuário.
- Com o OK do usuário, grave: `init-check "<comando>"` (opções `--shell bash|powershell|cmd`, `--timeout <seg>`).
- O check roda uma vez, no fim (passo 7), pelo comando `check`. Nenhum hook roda o check nem a suíte sozinho.
- Num projeto pesado, o check pode rodar em outra máquina, desde que o comando saia com o código do teste.

## 3. Testes pelo oráculo

- Rode `red`. Nessa fase só o subagente `tiago:test-oracle` pode editar arquivos de teste.
- Delegue ao `tiago:test-oracle` (Agent tool, `subagent_type: "tiago:test-oracle"`) passando:
  - os critérios de aceite ou o relato do bug, literalmente;
  - os caminhos úteis para chamar o código (API pública, fixtures, testes vizinhos);
  - o comando de teste.
- Não passe o plano de implementação além das interfaces.
- Confira no relatório que os testes falham pelo motivo certo, não por erro de import ou sintaxe.

## 4. Aprovação

Mostre ao usuário a tabela critério → teste → valor esperado (com a origem de cada valor). Para ajustar, peça ao oráculo e mostre de novo. Não siga sem a aprovação.

## 5. Trava

Rode `lock`. A partir daqui nenhum agente edita testes. O hook nega edições pelo Edit e pelo Write. Uma mudança feita por outro caminho (shell) aparece no `status` como integridade ALTERADA.

## 6. Implementação

- Implemente em incrementos pequenos. A cada passo, rode só os testes travados do que você mexeu (o arquivo de teste daquele módulo), não a suíte inteira.
- Não altere, pule nem contorne testes.
- Se um teste parecer errado ou a tarefa for impossível como especificada, pare e reporte ao usuário com a evidência. Se ele concordar: `unlock`, o oráculo corrige o teste, nova aprovação, `lock`.
- Se a mesma correção falhar duas vezes, pare de empilhar tentativas: resuma o que aprendeu e reformule ou consulte o usuário.

## 7. Fim

- Ao concluir o código, rode `status`. Se a integridade estiver ALTERADA, rode `restore` e reporte ao usuário o que tinha mudado.
- Depois rode o check uma vez: `check` roda a suíte inteira. Pronto = check verde depois da última mudança. Reporte o comando e o resultado. Se estiver vermelho, corrija e rode `check` de novo só depois da correção.
- Com o usuário satisfeito, rode `unlock` para encerrar o fluxo.
