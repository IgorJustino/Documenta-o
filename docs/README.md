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
| Regras de negócio catalogadas | 87 |
| Requisitos funcionais | 44 |
| Testes automatizados | 108 |

<p class="legenda">Fonte: servidor de demonstração do protótipo, consultado em 08/12/2026 (bens, acervo e unidades); código-fonte do protótipo no commit <code>ae377c5</code>, de 09/12/2026 (regras, requisitos e testes).</p>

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

## Histórico de versões

| Versão | Data | Descrição | Autor | Revisor |
|---|---|---|---|---|
| 1.0 | 08/12/2026 | Versão inicial. | — | — |
| 1.1 | 09/12/2026 | Contagens atualizadas ao commit `3506254` do protótipo (85 regras, 44 requisitos funcionais, 104 testes). | — | — |
| 1.2 | 10/12/2026 | Contagens atualizadas ao commit `ae377c5` do protótipo (87 regras, 108 testes). | — | — |
