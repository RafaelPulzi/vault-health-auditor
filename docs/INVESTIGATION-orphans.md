# Investigação: por que 94% das notas eram marcadas?

Registro da análise feita sobre o resultado de auditoria de 2026-04-22
(4.460 arquivos, 9.156 Issues, score 55), cruzado com o vault real que o
produziu (5.048 notas `.md`). Escrito para que a hipótese **refutada** abaixo
não seja reaberta.

## A pergunta

`orphan-note` (4.175 Issues) e `note-age` (4.290) somavam 94% de todas as
Issues, em 4.448 arquivos distintos. Praticamente toda nota do vault recebia os
dois carimbos. A suspeita inicial era bug de indexação.

## Hipótese refutada: embeds ignorados no índice de links

**Suspeita:** o índice de links conta apenas `metadataCache.getFileCache().links`,
que não inclui embeds (`![[...]]`), links em frontmatter nem tags. Num vault que
usa embeds largamente, isso produziria orphans falsos em massa.

**Resultado: a hipótese não se sustenta.** Reconstruindo o grafo de links do
vault real e cruzando com os 4.175 orphans reportados:

| | |
|---|---|
| Orphans reportados | 4.175 |
| Já deletados/renomeados desde a auditoria | 2.586 |
| Ainda existentes | 1.589 |
| → órfãos legítimos (zero link em qualquer direção) | 876 |
| → têm link, mas o arquivo foi modificado *depois* da auditoria | 696 |
| → têm link e estão **intocados** desde a auditoria | **3** |

Três falsos positivos em 1.589. O `orphan-note` estava substancialmente correto.
Os 696 são deriva natural de oito meses de edição, não erro de medição.

> Nota metodológica: o recorte por data de modificação é o que separa deriva de
> defeito. Sem ele, 713 arquivos "com link marcados como órfãos" parecem bug, e
> não são.

## O achado real: isto é produto, não corretude

No vault inteiro, **2.557 de 5.048 notas (51%) não têm link nenhum**. Ser órfã é
o estado *normal* da maioria das notas, não uma anomalia. Marcar metade do vault
como `warning` é ruído por desenho, não por defeito — nenhum conserto de
indexação muda isso.

A mesma leitura vale para `note-age`: mediana de 495 dias, p95 de 1.013, e 2.756
notas acima de um ano. O vault é majoritariamente arquivo histórico de estudos
concluídos. "Sem revisão há 495 dias" descreve uma matéria encerrada, não um
defeito. O campo `reviewed_at`, que a regra privilegia, é usado por **1** nota.

Daí vêm as decisões de Baseline/Delta (mostrar o que mudou, não o que existe),
Attention Budget, e Stale Note como descumprimento de promessa declarada — todas
registradas no glossário.

## Bugs confirmados no caminho

Estes são defeitos reais, independentes da passagem do tempo:

1. **`dump-page` detecta o oposto do que nomeia.** 160 dos 166 "dump pages" têm
   **zero links**; apenas 1 cruzou o limiar de 35. A regra dispara quase sempre
   pelo ramo de densidade de parágrafos, que é baixa em prosa longa bem escrita.
   Uma dump page de verdade — lista de links, linhas curtas — tem densidade alta
   e **escapa**. Daí a divisão em `link-dump` e `wall-of-text`.

2. **Detecção de claims em português estava morta.** O padrão assertivo do
   detector trazia `é` e `são` com encoding corrompido, então nenhum dos dois
   casava com texto real. Só o ramo em inglês funcionava.

3. **Exclusão de pastas nunca funcionou neste vault.** O default exclui
   `Templates`; o vault tem `98 - Templates`. O casamento é por prefixo exato,
   sem glob e sem casar segmento intermediário — 15 Issues vieram de lá,
   incluindo dois templates marcados como órfãos.

4. **Auditoria incremental nunca remove Issues de arquivos deletados.** Um
   arquivo apagado não está entre os elegíveis, logo nunca entra no conjunto de
   caminhos tocados, e suas Issues sobrevivem indefinidamente à mesclagem. A
   distinção entre marcar como sujo e marcar como deletado existe no nome dos
   métodos e em nenhum outro lugar. Só uma auditoria completa limpa.

5. **Duas das oito regras nunca dispararam** — ver
   [ADR 0003](./adr/0003-taxonomia-descoberta-nao-prescrita.md).
