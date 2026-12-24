---
status: accepted
---

# A taxonomia de Note Types é descoberta, não prescrita

O plugin não traz Note Type Policies pré-configuradas. Em vez disso, ele varre o
vault, apresenta os Note Types que de fato existem com a frequência de cada
campo de frontmatter dentro deles, e deixa o usuário promover um campo a
obrigatório. Nenhuma política existe até que o usuário declare uma.

## Considered Options

A versão anterior trazia quatro políticas default derivadas do vocabulário
Zettelkasten canônico — `book`, `article`, `permanent`, `fleeting`. Uma
auditoria do vault do próprio autor mostrou o problema: 1.508 notas tipadas,
com taxonomia própria e inteiramente diferente (`video`, `project`,
`rpg-material`, `movie`, `artwork`, `manga`, `gameNote`, `playlist`, `quote`),
das quais apenas `book` coincidia com um default. As regras que dependem de
política produziram **zero** Issues em 4.460 arquivos: a funcionalidade mais
distintiva do plugin estava inerte até no vault de quem a escreveu.

## Consequences

Num vault recém-instalado, as regras dependentes de política ficam silenciosas
até o usuário configurar algo — e isso é correto, porque o plugin não tem base
para afirmar que uma nota `type: movie` deveria ter um campo `director`.

Em compensação, a descoberta de tipos é o que depois torna o autofix possível:
para sugerir um valor ausente, é preciso antes saber qual é o valor típico
daquele campo naquele tipo. Prescrever a taxonomia fecharia essa porta.
