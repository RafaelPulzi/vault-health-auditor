# 0.2.0 — A fila de revisão

## Problem Statement

O motor agora me diz coisas verdadeiras e me mostra o que mudou, mas a tela
continua sendo uma pilha de blocos com JSON cru despejado dentro de `<pre>`,
espremida numa coluna lateral de 300 pixels. Eu consigo ler que existem 47
regressões; não consigo **trabalhar** nelas.

Quando quero resolver uma Issue, eu copio o caminho da nota, procuro ela no
explorador de arquivos, abro, conserto, volto ao dashboard e mando rodar tudo de
novo para descobrir se funcionou. Não há como dispensar uma Issue da qual eu
discordo sem editar a configuração à mão. Não há onde a evidência caiba na tela.

## Solution

A tela principal vira uma **fila de revisão**: uma Issue por vez, em card
grande, com a evidência legível, e três ações — abrir a nota, dispensar, pular.
A fila tem fim: ela apresenta no máximo o Attention Budget de Issues, priorizando
Regressions, e eu a **termino**. Terminar a fila é o estado de sucesso, e é a
primeira vez que esse plugin oferece um.

A tabela de notas continua existindo, como segunda aba, para consulta — o modo
de olhar o vault inteiro, não o modo de trabalhar nele.

O dashboard sai da barra lateral e passa a abrir como aba no workspace
principal, porque nem o card de evidência nem a tabela cabem com dignidade em
300 pixels.

## User Stories

1. Como usuário, quero revisar uma Issue por vez, para decidir com calma em vez de encarar uma lista.
2. Como usuário, quero ver a evidência que motivou a Issue dentro do card, para julgar se concordo sem abrir a nota.
3. Como usuário, quero abrir a nota direto do card, para consertar sem procurar o arquivo à mão.
4. Como usuário, quero dispensar a Issue do próprio card, para registrar discordância sem sair do fluxo.
5. Como usuário, quero pular uma Issue sem dispensá-la, para adiar a decisão sem perder a Issue.
6. Como usuário, quero ver quantas Issues restam na fila, para saber quanto falta.
7. Como usuário, quero chegar ao fim da fila e ver que terminei, para ter uma sensação de conclusão que uma lista infinita nunca dá.
8. Como usuário, quero que a fila me mostre primeiro as Regressions, para tratar o que piorou antes do acervo.
9. Como usuário, quero que a fila respeite o Attention Budget, para que um vault de cinco mil notas não produza uma fila infinita.
10. Como usuário, quero ajustar o Attention Budget, porque minha disposição para revisar varia.
11. Como usuário, quero que a dispensa tenha efeito imediato na fila, sem esperar nova auditoria, para que a interface não pareça travada.
12. Como usuário, quero que a nota que acabei de consertar seja reavaliada quando eu voltar ao plugin, para ver a Issue desaparecer.
13. Como usuário, quero abrir o dashboard como aba principal, para que a interface tenha largura para existir.
14. Como usuário, quero uma segunda aba com a tabela de notas, para consultar o vault inteiro quando for esse o meu objetivo.
15. Como usuário, quero ordenar a tabela por impacto, para encontrar os Offenders.
16. Como usuário, quero expandir uma linha da tabela e ver as Issues daquela nota, para entender por que ela é um Offender.
17. Como usuário, quero filtrar por pasta, tipo e regra, para focar numa parte do vault.
18. Como usuário, quero ver o Health Score e sua variação desde a última auditoria, para acompanhar tendência em vez de valor absoluto.
19. Como usuário, quero ver a evolução do score ao longo das auditorias, para saber se o esforço de curadoria está rendendo.
20. Como usuário, quero ver quantas Issues surgiram e sumiram desde a última auditoria, logo no topo.
21. Como usuário, quero acompanhar o progresso de uma auditoria em andamento, para saber que ela não travou.
22. Como usuário, quero que a interface siga o tema do meu Obsidian, claro ou escuro, para que o plugin não destoe do resto do app.
23. Como usuário de teclado, quero percorrer a fila sem mouse, para revisar rápido.
24. Como usuário de leitor de tela, quero que as ações do card tenham rótulos, para conseguir usar o plugin.
25. Como usuário, quero ver os Note Types descobertos no meu vault na tela de configurações, com a frequência de cada campo, para entender minha própria taxonomia.
26. Como usuário, quero promover um campo a obrigatório com um clique, a partir dessa tela, para transformar convenção em regra sem editar JSON.
27. Como usuário que nunca rodou uma auditoria, quero uma tela inicial que me diga o que fazer, em vez de um painel vazio.
28. Como usuário cuja fila está vazia porque nada piorou, quero que a tela diga isso claramente, para distinguir "tudo em ordem" de "nada foi medido".
29. Como usuário, quero reabrir o que dispensei, para corrigir uma dispensa feita por engano.
30. Como mantenedor, quero que a lógica da fila seja testável sem renderizar componente, para que a suíte não dependa de DOM.

## Implementation Decisions

**A unidade da tela principal é a Issue, não a nota.** A fila é o modo de
trabalho; a tabela orientada à nota é o modo de consulta, e vive em segunda aba.
Essa escolha define o resto do layout.

**O dashboard passa a abrir no workspace principal**, não na folha lateral
direita. O widget de barra lateral fica fora desta versão.

**Svelte 5 com runes.** Os cinco componentes e os dois stores atuais são
descartados, não aproveitados: são esqueletos de 8 a 16 linhas, nunca foram
integrados, e não há dependência de Svelte nem plugin de build no projeto. As
runes substituem os stores. O build ganha a transformação de componentes.

**A projeção da fila é uma função pura**, separada da renderização: recebe o
resultado da auditoria, as dispensas e o Attention Budget, e devolve a fila
ordenada. É nessa fronteira que a lógica é testada, e é o que permite que os
componentes contenham apenas apresentação.

**Ordenação da fila:** Regressions antes de acervo; dentro de cada grupo, por
impacto no Health Score decrescente. O Attention Budget corta o fim da fila, não
o começo.

**A dispensa é otimista na interface** e persistida em seguida; a fila avança
imediatamente.

**A tela de configurações passa a exibir a descoberta de Note Types** entregue
pela 0.1.0, com a frequência de campos por tipo e a ação de promover campo a
obrigatório. É aqui que aquela capacidade vira produto.

**Estados vazios são distintos e nomeados:** nunca auditado, fila vazia por
tudo em ordem, e fila vazia por tudo dispensado. Os três hoje produziriam a
mesma tela em branco.

**Tema e acessibilidade:** a interface usa as variáveis de tema do Obsidian em
vez de cores próprias, para acompanhar claro e escuro. As ações do card são
alcançáveis por teclado e rotuladas.

## Testing Decisions

Um bom teste aqui afirma sobre a **fila resultante**, não sobre o DOM: dada uma
auditoria, um conjunto de dispensas e um orçamento, qual é a sequência de Issues
apresentada e em que ordem.

**Seam 2 do projeto — a projeção da fila.** Função pura, sem Obsidian e sem
renderização. Cobre Attention Budget, filtragem por Dismissal, priorização de
Regressions e ordenação por impacto. Prior art: os testes de scoring, que já
seguem esse formato de entrada e saída puras.

**Sem testes de componente Svelte.** A lógica inteira vive na projeção; os
componentes renderizam o que recebem. Verificação visual é manual, contra o
vault sintético que a 0.1.0 entrega.

## Out of Scope

- Autofix e qualquer escrita em notas.
- Widget da barra lateral.
- Health Score por pasta ou domínio.
- Ações em lote na tabela.
- Gráfico de tendência além da série de score que já é persistida.

## Further Notes

Esta spec depende inteiramente da 0.1.0: sem Baseline, Delta, Dismissal e
Attention Budget, a fila não tem o que ordenar nem o que cortar, e sem a
descoberta de Note Types a tela de configurações não tem o que mostrar.

A submissão à loja de plugins da comunidade acontece **nesta** versão, não na
anterior. A revisão é lenta e pública, e chegar lá com o dashboard de `<pre>` e
JSON cru desperdiçaria a primeira impressão.
