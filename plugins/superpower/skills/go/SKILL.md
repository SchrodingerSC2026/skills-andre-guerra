---
name: go
description: Ciclo completo num comando só (plano, revisão do plano, execução sem subagente, verificação independente e revisão de código quando houver código, resumo), em cima das skills do plugin superpowers. Usar SOMENTE quando o usuário digitar /superpower:go.
disable-model-invocation: true
argument-hint: <tarefa>
---

# /superpower:go

Ciclo completo num comando só: **plano → revisão do plano → execução → verificação → revisão de código (se houver código) → resumo.**
A tarefa é o texto que veio depois do comando. Se veio vazio, pergunte qual é a tarefa (por `AskUserQuestion`) e só então comece.

**Requisito:** o plugin `superpowers` (loja `claude-plugins-official`) instalado. Esta skill orquestra as skills dele (`writing-plans`, `executing-plans`, `verification-before-completion`, `requesting-code-review`); sem ele, diga isso e pare.

## O que digitar o comando autoriza

- **Executar o plano sem pedir permissão** depois de revisá-lo: não há pergunta de "posso seguir?" entre as etapas.
- **Disparar exatamente dois subagentes sem perguntar:** um na verificação e, se houver código, um na revisão de código. Qualquer outro subagente segue a regra do ambiente.
- **Não autoriza:** merge, push, PR, deploy, publicação, envio de mensagem, gravação em banco de produção ou nada que saia desta máquina. Nada se abre por conta própria. As regras do `~/.claude/CLAUDE.md` e do `CLAUDE.md` do projeto continuam valendo por inteiro, inclusive o que elas declaram protegido.

Anuncie no começo, em uma linha: "Usando /superpower:go: plano, execução, verificação e resumo, sem parar entre as etapas."

## 1. Plano

Invoque `superpowers:writing-plans` com a ferramenta Skill e escreva o plano da tarefa. Ajustes que vencem o texto dela:

- **Onde salvar:** no scratchpad da sessão (ou numa pasta temporária, se não houver), com nome simples e sem data na frente (ex.: `plano_<assunto>.md`). O plano é instrumento de trabalho, não entregável: não criar `docs/superpowers/` dentro do projeto nem de repositório de terceiro.
- **Sem brainstorming e sem perguntas de rotina.** Só pergunte se a tarefa admitir duas leituras que levam a trabalhos diferentes; nesse caso, uma pergunta só, por `AskUserQuestion`, com o contexto dentro dela.
- **Pule o "Execution Handoff":** não pergunte qual forma de execução. A escolha já está feita: execução na própria sessão (inline), sem subagente.

## 2. Revisão do plano (na sessão, sem subagente)

Releia o plano contra a tarefa e corrija ali mesmo, sem pedir aprovação:

- Cada pedido da tarefa tem uma etapa que o entrega? Pedido sem etapa ganha etapa.
- Cada etapa que roda comando tem o resultado esperado escrito?
- Nenhum marcador vazio ("TODO", "a definir", "ajustar depois").
- O plano não toca o que as regras proíbem (merge, push, PR, deploy, publicar, enviar, apagar dado, o que o ambiente declara protegido) nem o que a tarefa não pediu. Se a tarefa só se cumpre fazendo uma dessas coisas, **pare e pergunte** antes de executar.

Registre em uma linha o que a revisão mudou (ou "revisão sem mudança") e siga direto para a execução.

## 3. Execução (na sessão, sem nenhum subagente)

Invoque `superpowers:executing-plans` com a ferramenta Skill e execute o plano inteiro. Ajustes que vencem o texto dela:

- **Nenhum subagente nesta etapa**, inclusive o revisor final que ela manda disparar: a revisão final é a etapa 5 deste fluxo, e a verificação é a etapa 4.
- **Não invoque `superpowers:finishing-a-development-branch`** no fim: ela oferece merge e PR. Em repositório git, commit na branch de trabalho é livre; merge, push e PR nunca.
- **Pasta sem git:** pule worktree e os scripts de ledger (`sdd-workspace`, `task-start`, `task-done`), mantenha o registro de progresso num `progresso.md` no scratchpad, e **antes de editar qualquer arquivo existente, copie o original para o scratchpad** (é a base da revisão de código na etapa 5).
- **Repositório git:** guarde o SHA de partida (`git rev-parse HEAD`) antes da primeira mudança; é a base da revisão de código.
- As quatro paradas da skill continuam valendo: operação irreversível ou destrutiva, ação sensível de segurança, efeito fora desta máquina, ou plano quebrado a ponto de todo caminho ser chute. Nesses casos, pare e pergunte. Fora disso, decida, registre a decisão como `Decisão: <o quê> / <por quê> / <custo se errado>` e siga.

## 4. Verificação (um subagente)

Invoque `superpowers:verification-before-completion` com a ferramenta Skill. Depois dispare **um** subagente (`general-purpose`) com este briefing, preenchido:

> Verifique de forma independente se a tarefa abaixo foi cumprida. Você não participou da execução: não confie no relato de quem executou.
> Tarefa: <texto da tarefa>
> Plano: <caminho do plano>
> Arquivos criados ou alterados: <lista com caminho completo>
> Como provar: <os comandos de teste/execução e os resultados esperados do plano>
> Regras: não edite nenhum arquivo; rode os comandos você mesmo e leia a saída inteira; todo número que o resultado afirmar, recalcule por um caminho diferente do usado na execução (outro agrupamento, outra fonte, contagem sobre a origem crua); divergência se relata, não se escolhe um lado.
> Responda com: veredito por item da tarefa (CUMPRIDO / NÃO CUMPRIDO / NÃO VERIFICÁVEL), e para cada um o comando rodado, o resultado e o arquivo, linha e trecho que provam. Sem isso, o item conta como não verificado.

Ao receber o relato, confira você mesmo pelo menos uma das provas dele (rode o comando ou abra o trecho citado). Item NÃO CUMPRIDO: corrija na sessão **uma vez**, rode de novo os comandos daquele item e anote o resultado. Não dispare segundo verificador.

## 5. Revisão de código (um subagente, só se houver código)

**Há código** quando a execução criou ou alterou script, código-fonte, consulta SQL, teste, hook ou configuração de software (`.py`, `.ps1`, `.sql`, `.ts`, `.tsx`, `.js`, `.json` de configuração, etc.). Só documento, planilha, texto ou memória: pule esta etapa e diga no resumo que ela não se aplicava.

Havendo código, invoque `superpowers:requesting-code-review` com a ferramenta Skill e dispare **um** subagente (`general-purpose`) preenchendo o modelo `code-reviewer.md` dela:

- Em git: `BASE_SHA` é o SHA de partida guardado na etapa 3 e `HEAD_SHA` é o `git rev-parse HEAD` de agora.
- Sem git: no lugar dos SHAs, passe a lista de arquivos alterados e, para cada arquivo que já existia, o caminho da cópia original guardada no scratchpad (o revisor compara os dois).

Retorno: Crítico e Importante entram numa única rodada de correção na sessão, cada correção provada por teste ou por execução que antes falhava e agora passa. Menor não se corrige: vai para o resumo como "ficou de fora". Não dispare segundo revisor.

## 6. Resumo final (curto)

Na língua do usuário, conclusão primeiro, cabendo numa tela:

1. **Status:** `VALIDADO`, `VALIDADO COM RESSALVAS` ou `NÃO VALIDADO`, com a prova em uma linha (comando → resultado).
2. **O que foi feito:** de 3 a 6 linhas.
3. **Arquivos:** caminhos criados ou alterados, em texto (nada se abre).
4. **Decisões tomadas sem perguntar** (as linhas `Decisão:`), se houver.
5. **Ficou de fora:** os achados menores da revisão e o que não pôde ser verificado, se houver.

Depois do resumo, apague do scratchpad as cópias de originais e o `progresso.md`; o plano fica, e o caminho dele vai no resumo.
