# Patrimônio do MRE · Documentação

Documentação do sistema de registro do patrimônio do Ministério das Relações Exteriores: requisitos, regras de negócio, processos, modelos, arquitetura e qualidade do protótipo que substitui as planilhas de patrimônio da CPAT e apoia a CGPH no acompanhamento do acervo.

## Conteúdo

| Seção | Artefatos |
|---|---|
| 1. Visão geral | Contexto, diagrama de contexto, Ishikawa, 5W2H, glossário, partes interessadas |
| 2. Requisitos | Engenharia de requisitos, RF, RNF (URPS+), backlog (temas, épicos, histórias, MoSCoW), matriz de rastreabilidade, DoR/DoD |
| 3. Regras de negócio | Catálogo RN01–RN74 com fonte, implementação, teste e situação |
| 4. Domínio | Modelo conceitual, modelo de dados (DER) |
| 5. Processos | Movimentações, verificações, inventário anual da SERE, comunicação de movimentação (proposta) |
| 6–7. Comportamento | Diagramas de estados, casos de uso, matriz de permissões |
| 8. Arquitetura | Visão arquitetural, implantação, decisões (ADR) |
| 9. Dados | Importação das planilhas, qualidade dos dados |
| 10. Qualidade | Estratégia de testes, análise funcional, roadmap |
| 11. Operação | Instalação, comandos de manutenção |

## Visualizar localmente

```bash
cd docs
python3 -m http.server 3000
# abra http://localhost:3000
```

Ou, com Node.js: `npx docsify-cli serve docs`.

## Publicação

A cada push na branch `main`, a GitHub Action `.github/workflows/docsify.yml` publica a pasta `docs/` na branch `gh-pages`. Em *Settings → Pages*, selecione a branch `gh-pages` como origem.

## Contribuição

Ver [CONTRIBUTING.md](CONTRIBUTING.md).
