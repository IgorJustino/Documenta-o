# Como contribuir

1. Use o [modelo de página](docs/_modelo.md): Introdução, conteúdo, Pendências, Fontes e Histórico de versões.
2. Diagramas em Mermaid, com legenda `Figura N` e fonte.
3. Não reutilize nem renumere identificadores (`RF`, `RNF`, `US`, `RN`, `UC`, `ADR`, `AF`). Itens removidos ficam marcados como "descontinuado".
4. Toda afirmação sobre o sistema cita o código (`inventario/arquivo.py › funcao`) ou a fonte normativa (manual, item).
5. Ao alterar regra ou requisito, atualize o [catálogo de regras](docs/RegrasDeNegocio/3.RegrasDeNegocio.md) e a [matriz de rastreabilidade](docs/Requisitos/2.4.MatrizDeRastreabilidade.md).
6. Registre a alteração no histórico de versões da página, com autor e revisor.
7. Mensagens de commit no padrão Conventional Commits (`docs: …`, `fix: …`).
