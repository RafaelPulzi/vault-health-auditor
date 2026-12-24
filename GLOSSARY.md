# Glossary

Vocabulário canônico do Vault Health Auditor. Nomes dos termos em inglês, porque
são eles que aparecem no código; definições em português.

Este arquivo define **o que as palavras significam**, não como as coisas são
implementadas. Se uma entrada começar a descrever estrutura de dados ou
algoritmo, ela está no lugar errado.

---

## Audit

Uma execução do conjunto de regras sobre um conjunto de notas, produzindo
Issues e um Health Score. Toda Audit é **somente leitura** sobre as notas.

- **Full Audit**: cobre todas as notas elegíveis do vault.
- **Incremental Audit**: cobre apenas as notas alteradas desde a última
  execução, e reaproveita os resultados das demais.

## Attention Budget

O número máximo de Issues que o plugin apresenta ao usuário de uma vez. Existe
porque um vault grande produz milhares de Issues legítimas, e uma lista
completa não é acionável. O orçamento é uma decisão de produto, não uma
limitação técnica: o que fica de fora continua contado no Health Score.

## Baseline

O estado de referência contra o qual a Audit seguinte é comparada. É o que
permite responder "o que piorou?" em vez de "o que está ruim?".

## Delta

A diferença entre a Audit atual e a Baseline. Divide-se em:

- **Regression**: Issue que não existia na Baseline e existe agora.
- **Resolution**: Issue que existia na Baseline e não existe mais.

Uma Issue que existe em ambas não é Delta: é acervo.

## Dismissal

A declaração explícita do usuário de que uma Issue, para aquela nota, é
aceitável e não deve voltar a ser apresentada. Uma Issue dispensada continua
sendo verdadeira — o plugin não muda de opinião sobre ela; apenas para de
pedir atenção. Distinto de ignorar uma pasta ou desligar uma regra, que
impedem a Issue de ser produzida.

## Health Score

Nota de 0 a 100 que resume o estado do vault, derivada do impacto acumulado
das Issues em relação ao número de notas auditadas. É um indicador de
tendência: seu valor absoluto significa pouco, sua variação significa muito.

## Ignored Path / Ignored Tag

Pasta ou tag cuja presença exclui a nota da Audit por completo. Notas excluídas
não produzem Issues e não entram no denominador do Health Score — elas são
invisíveis para o plugin, não "aprovadas" por ele.

## Issue

Uma constatação específica, sobre uma nota específica, produzida por uma Rule
específica. Toda Issue carrega severidade, categoria e impacto no score.
Uma Issue é uma afirmação sobre a nota, não uma ordem: o usuário pode
concordar e corrigir, ou discordar e dispensá-la (ver Dismissal).

## Link Dump

Nota cujo conteúdo é predominantemente uma lista de links sem prosa que os
conecte — acúmulo sem curadoria. Caracteriza-se por muitos links **e** pouco
texto corrido entre eles.

> Não confundir com Wall of Text, que é o defeito oposto. O termo anterior
> "Dump Page" cobria mal os dois e foi aposentado.

## Note Type

A categoria que a própria nota declara sobre si mesma, via frontmatter. A
taxonomia é **do vault**, não do plugin: o plugin descobre quais tipos existem
em vez de prescrever quais deveriam existir.

## Note Type Policy

O conjunto de expectativas que o usuário associa a um Note Type: quais campos
de frontmatter são obrigatórios, se um resumo é exigido, e em quanto tempo uma
nota daquele tipo deve ser revisada. Uma política é sempre uma escolha
declarada pelo usuário; o plugin pode sugeri-la a partir do que observa no
vault, mas nunca presumi-la.

## Offender

Nota que concentra alto impacto negativo no Health Score, somando todas as suas
Issues. Responde "por onde começar", enquanto a Issue responde "o que está
errado".

## Orphan Note

Nota que não possui links de entrada nem de saída para outras notas do vault.

> Em vaults reais, Orphan é frequentemente o estado **normal** da maioria das
> notas, não uma anomalia. O termo descreve uma propriedade do grafo, e não
> implica defeito.

## Rule

Um critério nomeado que examina uma nota e decide se produz Issues. Cada Rule
tem um identificador estável, uma categoria e um peso no Health Score.
Regras são independentes entre si: nenhuma Rule depende do resultado de outra.

## Snapshot

A fotografia de uma nota que as Rules examinam — seus metadados e,
opcionalmente, seu conteúdo. As Rules enxergam o Snapshot, nunca o arquivo.

## Stale Note

Nota que ultrapassou o prazo de revisão **que o usuário declarou** para o seu
Note Type, via Note Type Policy.

> Idade por si só não torna uma nota Stale. Uma nota de 2023 sobre uma matéria
> concluída está velha, não obsoleta. Staleness é o descumprimento de uma
> promessa de revisão, e sem promessa não há descumprimento.

## Unsupported Claim

Afirmação assertiva dentro de uma nota que não tem link, citação ou referência
nas proximidades. A detecção é heurística e assumidamente imprecisa: serve para
levantar suspeita, nunca para concluir.

## Vault Index

O mapa de ligações entre as notas elegíveis, usado pelas Rules que precisam
enxergar além da nota corrente.

## Wall of Text

Nota com volume substancial de texto distribuído em pouquíssimos parágrafos ou
sem divisão por headings — legível com dificuldade. Mede estrutura, não
tamanho: uma nota longa e bem seccionada não é Wall of Text.
