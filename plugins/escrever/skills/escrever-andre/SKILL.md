---
name: escrever-andre
description: Use quando for escrever ou reescrever, em português, um documento que alguém vai ler de ponta a ponta para entender e decidir (apresentação interna em PDF, relatório, nota técnica, seção de documento, explicação de regra, método ou cálculo), sobretudo com números, fórmulas, cenários ou regras de negócio; e ao ouvir "/escrever:escrever-andre", "escreva no meu padrão", "progressão lógica", "está desconexo". Quando o pedido for "explique com exemplo", a skill é a escrever-andre-exemplo. Não vale para resposta de chat, e-mail curto nem planilha.
---

# Escrever no padrão do André

O documento é uma **cadeia de perguntas** contada em **narrativa**: cada seção responde à pergunta que a anterior deixou, e o leitor nunca precisa adivinhar o que um termo quer dizer, de onde veio um número ou por que duas coisas estão juntas. Os números de cada passo são os reais, com a fonte.

Esta é a versão sem exemplo fictício. A versão com um caso fictício atravessando o texto é a skill `escrever-andre-exemplo`, deste mesmo plugin, que usa esta inteira e acrescenta o exemplo.

**Antes de escrever, ler o ambiente:** o `CLAUDE.md`, o `MEMORIA.md` e os `LEIA-ME` do projeto. Se eles apontarem um guia de escrita, um documento-modelo aprovado ou convenções próprias (moeda, formato de data, pontuação proibida, como nomear a empresa, palavras que não entram no entregável), tudo isso vale aqui e vence o que esta skill disser no mesmo ponto. Do documento-modelo se copia a cadeia de perguntas, o "Leitura:" e o tom.

## A forma do documento

1. **Título, data e "Cobertura."**: o primeiro parágrafo diz de quantos casos o documento fala, de que universo, com que valor, e o que ficou de fora e por quê (X de Y, nunca só X). Documento de regra, sem casos, diz a que universo a regra se aplica.
2. **A pergunta do documento**, em uma frase, e as alternativas que ele compara. Depois, o **roteiro** em uma frase com a ordem dos passos.
3. **Em resumo**: três ou quatro itens, cada um aberto por um **rótulo em negrito com o tema** (`\textbf{Base de cálculo:}`, `\textbf{Campanha:}`, `\textbf{Breakeven:}`) e seguido de uma frase completa com o número (ou a regra) e o que ele significa. É a única exceção ao "sem rótulo em negrito".
4. **Os passos**, cada um com um título em forma de pergunta (`Passo 1: quanto uma dívida precisa devolver?`), e dentro de cada um, nesta ordem:
   - a **ideia**, em prosa na primeira pessoa do plural, começando pela situação e pelo porquê;
   - a **fórmula** ou a **regra**, em notação que o leitor lê sem dicionário (`(1 + CDI + 6%)^(d/252)`, com "d: dias úteis do trecho" escrito embaixo), e cada símbolo definido na frase anterior ou seguinte;
   - os **números reais** aplicados a ela, com a fonte e as contas intermediárias à vista (tabela ou gráfico, quando houver, vem aqui, com a leitura dele); passo de regra sem número mostra a quem a regra se aplica e o que acontece com o caso;
   - uma caixa **"Leitura:"** com uma ou duas frases do que aquilo significa para quem decide.
5. **O que fica para decidir**: cada decisão aberta em um item, com as opções e o que cada uma muda, nos números já vistos.
6. **Glossário**, com todo termo que o texto usa.

Numa seção avulsa, a mesma ordem em miniatura: situação e pergunta, ideia, fórmula ou regra, número real, "Leitura:".

## As regras que fazem o texto funcionar

| Regra | Como aparece no texto |
|---|---|
| **O que fizemos é real e diz de onde veio.** | "na carteira (sistema de origem, consulta de 27/10/2026), ...". Cenário ilustrativo dentro de uma explicação ("se o CDI ficasse parado em 14%...") abre com "Num cenário fictício" e fecha dizendo que nenhuma conta do documento o usa. |
| **Conceito novo só entra quando resolve um problema já posto**, e ganha o nome nesse momento. | "Para essas, usamos uma aquisição teórica: ..." |
| **Uma régua por pergunta.** Cada medida responde uma pergunta só, e o rótulo diz qual. Comparar cenários exige a mesma régua nos dois. | "a régua da faixa decide se o acordo cumpre; o valor presente mede quanto ele vale, e é o mesmo nos dois cenários". |
| **Antecipar a pergunta natural** do leitor e respondê-la ali. | "Uma pergunta natural é por que o CDI+12 rende 41% e não 25,65%. A resposta está no Passo 1: ..." |
| **Todo número dentro da frase, com o que ele significa e a fonte**; taxa com os dois números que a produzem; valor com o universo no nome. | "das 88.201 dívidas, 81.540 foram compradas em 2026, e por isso as durations são curtas". |
| **Só o que a fonte diz.** Invariante, propriedade, conclusão ou **motivo** que o material não traz não entra, mesmo que pareça óbvio ("a soma dos ajustes é zero", "são títulos de recuperação quase nula"); se for preciso, mede-se antes e cita-se a medição, ou pergunta-se ao usuário. | |
| **O nome é o do mercado, nunca o apelido de trabalho.** Termo que nasceu na conversa ou no código não entra no documento; o substantivo vem completo. | "breakeven" no lugar de "falta"; "oferta publicada" no lugar de "par"; "fechamento necessário" no lugar de "breakeven da quinzena"; "valor de face" no lugar de "face do pricing"; "limite de desconto fixado" no lugar de "limite fixado"; "devedor" no lugar de "documento". |
| **Cortar o que só explica a engrenagem.** Sai a justificativa de uma dedução ("pedir de novo seria cobrar duas vezes"), a frase que só anuncia o passo seguinte ("a escada diz quanto ofertar, e a pergunta seguinte é..."), o histórico da decisão ("a única leitura que o comitê manteve") e o destino interno de um registro ("e o caso vai para o enquadramento de prescrição"). Fica a regra e o número. | "O que a dívida já recebeu no financeiro é descontado do mínimo, pelo valor nominal." |
| **A ênfase vem da frase.** Sem negrito no corpo, sem rótulo em negrito abrindo parágrafo (fora o resumo), sem resposta seca de uma palavra ("Não."); a outra marca é o "Leitura:" da caixa. | "Só contribuem os casos acima de R$ 10,00, porque..." no lugar de "Não. Só contribuem..." |
| **Convenções do ambiente**: as que o `CLAUDE.md` do projeto define. Sem nada definido: moeda e data no padrão do leitor, vírgula decimal em texto em português, e sem primeira pessoa informal para nomear a empresa no entregável (escrever sem sujeito, ou com o nome dela). | |

## Números e fórmulas

- Número de documento vem de script, nunca digitado: macros geradas (`numeros.tex`) e tabelas geradas, recalculadas por um segundo caminho que aborta se divergir.
- Frase que depende do tamanho de um número ("o dobro", "mais de três vezes", "de 91% a 71%") se reconfere a cada regeração.
- Fórmula vai em display matemático (`\[ ... \]` no LaTeX, `$$ ... $$` no Markdown), com os números dentro de `\text{}` para sair na fonte do texto; nunca em bloco de código, que no PDF sai ilegível.
- Fórmula longa demais para a linha se quebra em duas (`align*`, ou a legenda dos símbolos em display próprio), nunca se espreme.

## Antes de entregar

1. **Esqueleto aprovado antes do texto**: uma linha por seção com a pergunta e a resposta em uma frase; o documento só se escreve depois do "ok".
2. **Reler como leitor, parágrafo a parágrafo**: a abertura, o resumo e cada parágrafo de cada seção, escrevendo em uma frase o que se entendeu (do parágrafo e do documento até ali) antes de ler o seguinte. Cada seção responde à anterior? Algum termo usado antes de ser definido (o resumo é onde isso mais acontece)? Alguma conclusão que um parágrafo planta e outro, adiante, desfaz? Algum número sem fonte?
3. **Varreduras**: as palavras e a pontuação que as convenções do ambiente proíbem, e negrito fora de título e da caixa "Leitura:".
4. **Revisão do leitor, corrigida sem diagnóstico** (seção abaixo).
5. **PDF conferido renderizado, página a página**, depois da revisão: título órfão no pé, fórmula estourando a margem, tabela fora da largura, página com duas linhas.

## Revisão do leitor (a /review:narrative embutida)

Invocar esta skill já autoriza **um** agente revisor; não perguntar antes. O que ele achar se corrige aqui, sem levar diagnóstico ao usuário.

1. Preencher o briefing da `/review:narrative` (plugin `review` desta mesma loja: `plugins/review/skills/narrative/briefing_revisor.md`, instalado em `~/.claude/plugins/marketplaces/skills-andre-guerra/`) com o documento escrito (a fonte e o PDF, se houver), as planilhas ou scripts de onde os números saem, quem lê, e as notas de decisão do projeto (`CLAUDE.md`, `MEMORIA.md`, `LEIA-ME`). A saída do revisor vai para uma pasta temporária. Disparar um agente `general-purpose` novo com o briefing inteiro, sem dizer o que se espera achar. Sem o plugin `review` instalado, pular esta seção e dizer isso na entrega.
2. Conferir cada achado alto ou médio: o trecho citado está lá e diz o que o achado afirma; o número do achado, refeito por outro caminho com a definição que o documento declara. Achado sem trecho sai; número que diverge não se corrige.
3. Corrigir na fonte (o `.tex` ou o `.md`) os achados `Número`, `Universo`, `Narrativa` e `Leitura` conferidos e sem `estimativa`, e recompilar. O `Leitura` (conclusão errada que um parágrafo planta) se corrige no parágrafo que a planta, definindo o termo ali ou trazendo a definição para antes dele, e não só no que a desfaz. Correção que muda a ordem das seções, ou que mexe num parágrafo por causa de um `Leitura`, obriga a reler como leitor, parágrafo a parágrafo, do começo até o ponto corrigido (etapa 2 acima).
4. Os achados `Método`, os `estimativa` e os que divergiram ficam no texto como estão e vão, em uma linha cada, na mensagem de entrega, como pontos para o usuário decidir. O resto da revisão não vai para a mensagem.

## Erros que esta skill corrige (medidos sem ela)

| Sem a skill | Com a skill |
|---|---|
| Afirmação que o material não traz, escrita como fato | Só o que a fonte diz; o resto se mede ou fica de fora |
| Regra descrita em prosa, sem fórmula | Fórmula explícita, com cada símbolo definido |
| Negrito no corpo e em rótulos; "Não." abrindo resposta | Ênfase pela construção da frase |
| Voz impessoal, seções como blocos de perguntas e respostas soltas | "Nós", e cada seção nascendo da pergunta que a anterior deixou |
| Número real colado no fim, sem leitura | Número dentro da frase, com o que ele significa |
| Motivo plausível inventado para explicar a regra; fórmula em bloco de código | Só o motivo que a fonte traz; fórmula em display matemático |
| Apelido de trabalho ("falta", "par", "escada") e frases que explicam a engrenagem: numa edição do autor sobre um estudo de campanhas, 24 frases reescritas, a maioria trocando nome ou cortando explicação | Nome de mercado e frase curta com a regra e o número |
