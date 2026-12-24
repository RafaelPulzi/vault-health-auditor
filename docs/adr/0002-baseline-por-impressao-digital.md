---
status: accepted
---

# Baseline guarda impressões digitais, não Issues

A Baseline contra a qual o Delta é calculado armazena apenas o conjunto de
chaves `(caminho da nota, identificador da regra)` das Issues que existiam, e
não as Issues completas. A evidência textual é sempre recalculada na auditoria
corrente, porque é a única em que ela corresponde ao estado atual do arquivo.

## Consequences

Dois motivos, e o segundo é o que decide.

Tamanho: uma única auditoria de um vault de ~4.500 notas produziu ~9.200 Issues
e 4,4 MB de armazenamento, quase todo ele no campo de evidência. Guardar
Baseline e histórico nesse formato cresce sem teto.

Privacidade: o campo de evidência contém trechos literais do texto das notas, e
o armazenamento do plugin fica dentro do vault, que muita gente sincroniza com
serviços de terceiros. Uma Baseline de impressões digitais contém caminhos e
identificadores de regra, e nenhum conteúdo de nota.

O custo é que o histórico não permite reconstruir *o que* uma Issue antiga dizia,
apenas que ela existia. Para calcular Regression e Resolution isso basta, e
exibir evidência histórica nunca foi um objetivo — evidência antiga descreveria
um arquivo que já mudou.
