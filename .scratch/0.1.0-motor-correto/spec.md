# 0.1.0 — O motor diz a verdade

## Problem Statement

Rodo uma auditoria no meu vault e recebo 9.156 constatações sobre 4.460 notas.
O plugin me diz que o vault tem score 55 e que praticamente toda nota tem algo
errado. Eu abro o dashboard, leio "9.156 issues", e fecho — não porque a
informação esteja errada, mas porque não existe ação possível diante dela.

Pior: parte do que o plugin me diz é falso ou invertido.

- Ele me acusa de ter "páginas depósito" em notas que **não têm link nenhum** —
  são textos longos e bem escritos, exatamente o oposto de um depósito.
- Ele diz que metade das minhas notas são órfãs. Está correto, e é inútil: ser
  órfã é o estado normal da maioria das notas de qualquer vault.
- Ele diz que minhas notas estão "sem revisão recente" porque têm mais de 45
  dias. Minhas notas de faculdade são de 2023. Elas não estão com defeito, estão
  concluídas.
- Duas das oito regras nunca produziram uma única constatação no meu vault, que
  tem 1.508 notas tipadas — porque o plugin só conhece quatro tipos, e eu uso
  outros.
- Algumas mensagens aparecem como "Uma auditoria jÃ¡ estÃ¡ em execuÃ§Ã£o."

## Solution

O plugin para de me mostrar o retrato do vault e passa a me mostrar **o que
mudou**. Depois da primeira auditoria, ele guarda uma Baseline; nas seguintes,
a pergunta deixa de ser "o que está ruim?" e passa a ser "o que piorou desde a
última vez?". O acervo histórico continua contado no Health Score, mas não
compete pela minha atenção.

As regras passam a afirmar apenas o que conseguem sustentar: `dump-page` se
divide em `link-dump` e `wall-of-text`, cada uma detectando o que seu nome diz;
`stale` só dispara contra um prazo que eu mesmo declarei; e as políticas por
tipo passam a nascer da taxonomia que eu já uso, descoberta do meu vault, em vez
de uma taxonomia que o plugin presume.

Quando eu discordo de uma constatação, eu a **dispenso**, e ela não volta.

## User Stories

1. Como usuário de um vault grande, quero que a segunda auditoria em diante me mostre apenas o que mudou, para que eu possa agir em vez de me resignar.
2. Como usuário, quero que a primeira auditoria estabeleça uma Baseline explicitamente, para que eu entenda que o volume inicial é um ponto de partida e não uma lista de tarefas.
3. Como usuário, quero ver quantas Issues surgiram e quantas desapareceram desde a última auditoria, para medir se estou melhorando.
4. Como usuário, quero que uma Issue que existia antes e continua existindo seja tratada como acervo, não como novidade, para que ela não reapareça todo dia pedindo atenção.
5. Como usuário, quero dispensar uma Issue específica numa nota específica, para que o plugin pare de me cobrar sobre algo que eu já avaliei e aceitei.
6. Como usuário, quero que uma Issue dispensada continue contando no Health Score, para que dispensar não vire uma forma de enganar a mim mesmo.
7. Como usuário, quero que minhas dispensas sobrevivam ao renomeio de uma nota feito dentro do Obsidian, para não perder trabalho de curadoria.
8. Como usuário, quero que o plugin nunca escreva nas minhas notas, para poder confiá-lo com o vault inteiro.
9. Como usuário, quero que `link-dump` detecte notas que são de fato listas de links sem prosa, para encontrar o acúmulo sem curadoria que eu realmente tenho.
10. Como usuário, quero que `wall-of-text` detecte texto longo sem divisão, para encontrar notas que eu não consigo mais reler.
11. Como usuário, quero que `wall-of-text` ignore notas curtas, para que um parágrafo de 40 palavras não seja chamado de parede de texto.
12. Como usuário, quero que cada Issue me diga qual critério disparou, para eu poder julgar se concordo.
13. Como usuário, quero que `stale` fique em silêncio enquanto eu não declarar um prazo de revisão, para que idade por si só não seja tratada como defeito.
14. Como usuário, quero declarar prazos de revisão por Note Type, para que uma nota de projeto ativo e uma nota de matéria concluída sejam cobradas de formas diferentes.
15. Como usuário, quero que a severidade de uma nota vencida não escale só porque o tempo passou, para que meu arquivo histórico não vire uma lista de erros.
16. Como usuário, quero que o plugin me mostre quais Note Types existem no meu vault, para que eu veja minha própria taxonomia pela primeira vez.
17. Como usuário, quero ver, para cada Note Type, quais campos de frontmatter aparecem e em que proporção, para descobrir onde minha metadata é inconsistente.
18. Como usuário, quero promover um campo frequente a obrigatório para um tipo, para transformar uma convenção implícita em regra verificada.
19. Como usuário, quero que nenhuma política exista até que eu a declare, para que o plugin não invente expectativas sobre as minhas notas.
20. Como usuário com um vault recém-instalado, quero que as regras dependentes de política fiquem silenciosas, para não receber constatações que o plugin não tem base para fazer.
21. Como usuário, quero excluir uma pasta da auditoria escrevendo seu nome como ele aparece no meu vault, para que a exclusão funcione.
22. Como usuário, quero excluir pastas por padrão de caminho e não só por prefixo exato, para dar conta de vaults com numeração de pastas.
23. Como usuário, quero que notas excluídas não entrem no Health Score, para que exclusão signifique invisibilidade e não aprovação.
24. Como usuário, quero que uma nota que eu apaguei pare de aparecer nos resultados, para que a lista descreva o vault que eu tenho.
25. Como usuário, quero que a auditoria incremental remova as Issues de arquivos apagados sem me obrigar a rodar uma auditoria completa.
26. Como usuário, quero que a auditoria incremental reflita renomeios, para que uma nota não apareça duas vezes sob dois caminhos.
27. Como usuário, quero ver as mensagens do plugin em inglês por padrão, para que ele seja utilizável fora do Brasil.
28. Como usuário de língua portuguesa, quero ver as mensagens em português quando meu Obsidian está em português, sem configurar nada.
29. Como usuário, quero que nenhuma mensagem apareça com caracteres corrompidos, porque isso destrói a confiança no resto do que o plugin afirma.
30. Como usuário, quero que o Health Score varie de forma perceptível quando eu conserto coisas, para que ele funcione como indicador de tendência.
31. Como usuário, quero que o histórico de auditorias não inche o armazenamento do plugin, porque ele vive dentro do meu vault.
32. Como usuário que sincroniza o vault com serviços de terceiros, quero que o plugin não guarde trechos do texto das minhas notas, para não vazar conteúdo por um caminho que eu não escolhi.
33. Como mantenedor, quero que o resultado de auditoria não seja versionável por acidente, para não publicar meu vault.
34. Como mantenedor, quero um vault sintético de teste, para exercitar as regras sem usar notas reais.
35. Como mantenedor, quero que os screenshots do README venham do vault sintético, para documentar o plugin sem expor conteúdo pessoal.
36. Como mantenedor, quero que os testes exercitem as regras de verdade e não dublês, para que CI verde signifique alguma coisa.
37. Como mantenedor, quero que os testes afirmem sobre identificadores de regra e não sobre texto de mensagem, para que a internacionalização não quebre a suíte.
38. Como mantenedor, quero que as 8 regras estejam cobertas antes de submeter à loja, porque regra de auditoria errada destrói confiança de um jeito que bug de interface não destrói.
39. Como mantenedor, quero que o README descreva o que o plugin faz e não o que eu pretendia que ele fizesse, para não prometer camadas que não existem.
40. Como mantenedor, quero que finais de linha e codificação sejam normalizados pelo repositório, para que a classe de bug do mojibake não volte por outro editor.

## Implementation Decisions

**Baseline e Delta.** A Audit passa a produzir, além do resultado, a comparação
com a Baseline anterior. O resultado ganha a noção de Regression (Issue nova) e
Resolution (Issue que sumiu); uma Issue presente em ambas as execuções é acervo
e não é Delta. A Baseline armazena **apenas** o conjunto de chaves
`(caminho da nota, identificador da regra)`, nunca as Issues completas — ver
ADR 0002. A evidência textual é sempre a da auditoria corrente.

**Dismissal.** Novo conceito de primeira classe no domínio, persistido no
armazenamento interno do plugin, indexado por caminho de nota, e reconciliado no
evento de `rename` que o plugin já escuta. Não é gravado no frontmatter das
notas — ver ADR 0001. Uma Issue dispensada é omitida da apresentação mas
permanece no cálculo do Health Score.

**Divisão de `dump-page`.** A regra é aposentada e substituída por duas, com
identificadores novos: `link-dump` (muitos links **e** pouca prosa entre eles) e
`wall-of-text` (volume substancial de texto em pouquíssimos parágrafos ou sem
headings, com piso mínimo de palavras). A condição disjuntiva atual, que unia
dois critérios opostos sob um nome só, deixa de existir. Cada Issue identifica
qual critério disparou. Os identificadores antigos presentes em armazenamentos
existentes são descartados na migração, não remapeados: nenhum dos dois novos
significa o que o antigo significava.

**`stale` vira opt-in.** A regra só produz Issues para notas cujo Note Type tem
um prazo de revisão declarado em sua Note Type Policy. Sem política, silêncio.
A severidade deixa de escalar com múltiplos do prazo.

**Descoberta de Note Types.** Nova capacidade de varrer o vault e reportar os
Note Types existentes com a frequência de cada campo de frontmatter dentro de
cada tipo. As Note Type Policies default deixam de existir — ver ADR 0003. A
descoberta alimenta a configuração; ela não produz Issues por si mesma.

**Exclusão de caminhos.** O casamento passa a suportar padrões, e não apenas
prefixo exato de segmento inicial, de modo que uma pasta chamada `98 - Templates`
possa ser excluída por quem escreveu `Templates`. Notas excluídas continuam fora
do denominador do Health Score.

**Purga de arquivos deletados.** A auditoria incremental passa a distinguir
caminho sujo de caminho deletado — hoje os dois métodos do indexador são
idênticos em comportamento. Um caminho deletado remove as Issues daquele caminho
na mesclagem, sem depender de o arquivo ainda ser elegível.

**Internacionalização.** Todas as strings de usuário saem do código das regras,
do dashboard, dos comandos e da tela de configurações para um módulo de
mensagens, com inglês como idioma-fonte e português como locale adicional,
selecionado pelo locale do Obsidian. As Issues passam a carregar uma chave de
mensagem e seus parâmetros, não a frase montada: é isso que torna a tradução
possível e que elimina a classe de bug do mojibake na origem, em vez de corrigir
as ocorrências atuais.

**Armazenamento.** O formato ganha versão e migração, porque o resultado
persistido muda de forma (Baseline por impressão digital, Dismissals,
identificadores de regra novos).

**Repositório.** O resultado de auditoria passa a ser ignorado pelo controle de
versão. O gerador de scaffolding e sua segunda cópia do código-fonte são
removidos. Finais de linha e codificação passam a ser normalizados por
configuração do repositório, e o CI falha diante de sequências de mojibake ou
BOM no código-fonte.

**Fora desta spec, mas decidido:** o `main.js` versionado está desatualizado e
carrega o mojibake. A decisão sobre versioná-lo ou gerá-lo apenas na release
precisa ser tomada; enquanto não for, ele é artefato mentiroso no repositório.

## Testing Decisions

Um bom teste aqui afirma sobre **comportamento externo**: dado um vault, quais
pares `(caminho, identificador de regra)` a auditoria produz. Nunca sobre texto
de mensagem, que é internacionalizado, nem sobre a estrutura interna de
snapshots ou do registro de regras.

**Seam 1 — a auditoria completa e a incremental, sobre um Obsidian falso
alimentado por um vault sintético.** É a seam existente, reaproveitada com uma
mudança essencial: o construtor de snapshots e o registro de regras deixam de ser
dublês. Mocka-se apenas o `App` do Obsidian, cujo cache de metadata é simulado a
partir dos arquivos `.md` reais da fixture. Uma seam passa a cobrir as 8 regras,
os analyzers, exclusão por pasta e tag, scoring, Delta e purga de deletados.

> Prior art e sua limitação: o teste de engine existente mocka o construtor de
> snapshots **e** o registro de regras, injeta uma regra falsa que devolve uma
> Issue e verifica que saiu uma Issue. Ele é tautológico, e é por isso que cinco
> defeitos reais atravessaram um CI verde.

**Seam 2 — descoberta de Note Types**, sobre o mesmo vault falso da Seam 1.
Entry point próprio, infraestrutura compartilhada.

**Vault sintético.** 20 a 30 notas `.md` reais, cada caso de borda representado
nominalmente: a nota órfã, o link dump, a parede de texto, a nota tipada
incompleta, o link quebrado, a nota com tag excluída, a nota em pasta excluída, a
nota curta de um parágrafo que **não** deve disparar nada. O mesmo artefato serve
de fonte para os screenshots do README.

**Sem testes por regra individual.** As 8 regras são exercitadas pela Seam 1.
Testar uma regra isolada é onde o `dump-page` invertido sobreviveu: ele passava
em qualquer teste escrito a partir do próprio código. Os dois testes de analyzer
existentes são absorvidos pela Seam 1 e removidos, por serem seams baixas
redundantes.

**Condição de saída:** cobertura das 8 regras pela Seam 1 antes de qualquer
submissão à loja de plugins.

## Out of Scope

- A fila de revisão, os componentes Svelte e a mudança do dashboard para aba
  principal — tudo isso é a 0.2.0, e tem spec própria.
- Autofix de frontmatter. Depende da descoberta de Note Types, que esta spec
  entrega, mas quebra a garantia de somente-leitura e exige decisão própria.
- Health Score por pasta ou por domínio.
- Submissão à loja de plugins da comunidade. A 0.1.0 sai como release do GitHub,
  para instalação manual ou via BRAT.
- Widget da barra lateral.
- Melhoria da heurística de Unsupported Claims para além de consertar o padrão
  corrompido. A regra continua assumidamente imprecisa.

## Further Notes

O vocabulário desta spec é o do glossário do projeto, e os termos em maiúscula
estão definidos lá. Três deles foram renomeados ou redefinidos por causa desta
investigação: `dump-page` foi aposentado em favor de Link Dump e Wall of Text;
Orphan Note passou a descrever uma propriedade do grafo e não um defeito; Stale
Note passou a ser descumprimento de promessa declarada e não idade.

A análise que motivou este escopo está registrada no repositório, incluindo uma
hipótese que foi **refutada** — a de que a indexação de links ignorava embeds e
produzia órfãos falsos em massa. O cruzamento com o vault real mostrou 3 falsos
positivos em 1.589 notas verificáveis. Quem reabrir essa suspeita vai refazer
trabalho já feito.
