---
status: accepted
---

# Dismissals ficam fora das notas

Quando o usuário dispensa uma Issue, essa dispensa é gravada no armazenamento
interno do plugin, indexada pelo caminho da nota, e reconciliada no evento de
`rename` do vault — e **não** no frontmatter da nota. Gravar `vha_ignore:` no
frontmatter seria mais robusto (viaja com a nota, sobrevive a rename sem código
de reconciliação, sincroniza junto com o vault, é editável à mão), mas quebraria
a garantia de que o plugin nunca escreve nas notas do usuário.

## Consequences

Para um plugin de auditoria, a garantia de somente-leitura é um dos poucos
argumentos de confiança disponíveis na publicação: ele pede acesso a todo o
vault e devolve julgamentos sobre ele. Gastar essa garantia para economizar o
código de reconciliação de rename é mau negócio.

Em troca, as dispensas não sincronizam entre dispositivos a menos que o
armazenamento do plugin seja sincronizado junto, e um rename feito fora do
Obsidian (pelo explorador de arquivos, com o app fechado) perde a dispensa.
Ambos são aceitáveis: a perda é uma Issue reaparecendo, não dado destruído.

Se um dia o plugin ganhar autofix, a garantia de somente-leitura deixa de valer
e esta decisão deve ser revisitada — mas como mudança consciente e versionada,
não como efeito colateral.
