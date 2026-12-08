# Patrimônio do MRE

Documentação do sistema de registro do patrimônio do Ministério das Relações Exteriores, concebido para substituir as planilhas de patrimônio dos postos no exterior e da Secretaria de Estado (SERE) e centralizar a gestão conduzida pela **CPAT** (Coordenação de Patrimônio, Arquitetura e Engenharia), com apoio à **CGPH** (Coordenação-Geral de Patrimônio Histórico) no acompanhamento do acervo.

> [!NOTE]
> O sistema encontra-se em fase de **protótipo**, destinado à validação das regras de negócio com dados reais. Esta documentação descreve o protótipo, registra as divergências identificadas e propõe a evolução. Questões de segurança serão tratadas em etapa posterior.

## Em números

| Indicador | Valor |
|---|---|
| Bens ativos na SERE (planilha da CPAT) | 50.479 |
| Bens de acervo (conta 123110406 – Obras de arte e peças para exposição) | 3.855 |
| Unidades administrativas da SERE | 194 |
| Regras de negócio catalogadas | 74 |
| Requisitos funcionais | 39 |
| Testes automatizados | 92 |

<p class="legenda">Fonte: servidor de demonstração do protótipo e código-fonte, consultados em 08/12/2026.</p>

## Como ler esta documentação

| Se você quer… | Comece por |
|---|---|
| Entender o problema e o vocabulário | [Contexto](/VisaoGeral/1.Contexto.md) e [Glossário](/VisaoGeral/1.1.Glossario.md) |
| Saber o que o sistema faz e deve fazer | [Requisitos funcionais](/Requisitos/2.1.RequisitosFuncionais.md) e [Backlog](/Requisitos/2.3.Backlog.md) |
| Conferir uma regra do manual | [Catálogo de regras de negócio](/RegrasDeNegocio/3.RegrasDeNegocio.md) |
| Ver como as rotinas funcionam | [Processos](/Processos/5.1.Movimentacoes.md) e [Ciclos de vida](/CiclosDeVida/6.CiclosDeVida.md) |
| Avaliar a solução técnica | [Arquitetura](/Arquitetura/8.1.VisaoArquitetural.md) e [Decisões](/Arquitetura/8.3.Decisoes.md) |
| Saber o que falta e o que corrigir | [Análise funcional](/Qualidade/10.2.AnaliseFuncional.md) e [Roadmap](/Qualidade/10.3.Roadmap.md) |

## Convenções

- Identificadores estáveis: `RF` requisito funcional, `RNF` não funcional, `US` história de usuário, `RN` regra de negócio, `UC` caso de uso, `ADR` decisão de arquitetura, `AF` achado da análise funcional.
- Diagramas escritos em [Mermaid](https://mermaid.js.org/), versionados como texto.
- Cada página termina com **Pendências**, **Fontes** e **Histórico de versões**.
