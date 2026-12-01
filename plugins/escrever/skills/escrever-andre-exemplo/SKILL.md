---
name: escrever-andre-exemplo
description: Use quando for escrever ou reescrever, em português, um documento explicativo em que o leitor precisa ver o mecanismo funcionando num caso concreto antes dos dados reais (método, cálculo, fórmula, comparação de cenários, régua de preço); e ao ouvir "/escrever:escrever-andre-exemplo", "explique com exemplo", "com um exemplo que atravessa o texto", "exemplo fictício". Não vale para resposta de chat, e-mail curto nem planilha.
---

# Escrever no padrão do André, com exemplo

É a `escrever-andre` com **um exemplo fictício que atravessa o texto**: cada ideia aparece primeiro no exemplo, e só depois de o mecanismo estar claro nele a mesma conta vai para os dados reais.

**Leitura obrigatória antes de escrever:** a skill `escrever-andre`, deste mesmo plugin (`skills/escrever-andre/SKILL.md`), inteira, inclusive a leitura do ambiente que ela manda fazer. Tudo dela vale aqui, inclusive a revisão do leitor no fim; esta skill só acrescenta o que está abaixo. Se o ambiente apontar documentos-modelo com exemplo, aqui eles se copiam por inteiro.

## O que muda na forma do documento

A forma é a da `escrever-andre`, com três acréscimos:

1. **Depois da pergunta do documento, o exemplo fictício**, declarado como fictício: "o raciocínio segue uma dívida fictícia: ...". Diga o que é fictício e o que é real ("fictícia é só a dívida; o CDI, as taxas e as regras são os reais"). O roteiro vem logo depois, em uma frase.
2. **Em cada passo, os números do exemplo** aplicados à fórmula, com as contas intermediárias à vista, entre a fórmula e a caixa "Leitura:". Os números reais saem dos passos.
3. **Do exemplo para o real**, antes de "O que fica para decidir": a mesma conta nos dados reais, anunciada ("agora nas dívidas reais"), com a tabela comparativa e o gráfico, e a leitura deles.

Numa seção avulsa: situação e pergunta, ideia, fórmula, exemplo, "Leitura:", e o número real com a leitura dele.

## Regras do exemplo

| Regra | Como aparece no texto |
|---|---|
| **Exemplo é fictício e diz que é; o que fizemos é real e diz de onde veio.** | "No exemplo fictício, ..."; "na carteira (sistema de origem, consulta de 27/10/2026), ...". |
| **Um exemplo só, do começo ao fim.** O mesmo caso aparece em todo passo; nenhum passo troca de exemplo nem o deixa de fora. | "Na dívida do exemplo, os R$ 10.000,00 viram ..." |
| **Os números do exemplo também vêm de script**, recalculados por um segundo caminho que aborta se divergir. | |

## Antes de entregar (o que se soma à lista da escrever-andre)

- O esqueleto leva também o exemplo escolhido.
- Na releitura como leitor, parágrafo a parágrafo: o exemplo aparece em todo passo? Algum "exemplo" que parece o que fizemos, ou o contrário? No que se entendeu de cada parágrafo, anotar se o número do exemplo ficou tomado por dado real (ou o real pelo exemplo): é a conclusão errada típica desta skill, e se corrige no parágrafo que a planta.

## Erros que esta skill corrige (medidos sem ela)

| Sem a skill | Com a skill |
|---|---|
| Nenhum exemplo, ou exemplo isolado numa seção "Exemplo ilustrativo" depois da explicação abstrata | O exemplo entra em cada passo, logo depois da fórmula |
| Dado real entrando antes de o mecanismo estar claro | "Do exemplo para o real" só depois de todos os passos |
