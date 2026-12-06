# Turismo Internacional no Brasil | Business Intelligence

[🇧🇷 Português](#português) · [🇺🇸 English](#english)

<a name="português"></a>
## 🇧🇷 Português

### Visão geral

Projeto de Business Intelligence dedicado à análise do fluxo de chegadas de turistas internacionais ao Brasil, com foco em transformar dados públicos de turismo em informação útil para planejamento, monitoramento e tomada de decisão.

O repositório contém um relatório desenvolvido em Power BI e um pacote de dados associado à fonte pública do Ministério do Turismo. Esta documentação separa o que já está confirmado sobre a origem dos dados daquilo que ainda precisa ser validado diretamente no modelo e nos arquivos.

### Objetivo de negócio

Organizar uma visão analítica do turismo receptivo internacional brasileiro, permitindo investigar questões como:

- Como o volume de chegadas varia ao longo do tempo?
- Quais países de residência têm maior participação no fluxo?
- Como o perfil das chegadas se distribui entre as vias aérea, terrestre, marítima e fluvial?
- Existem padrões sazonais ou mudanças relevantes na composição dos fluxos?

As perguntas acima representam linhas de investigação. **Não são resultados já comprovados pelo projeto.**

### Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `Projeto-tursm.pbix` | Relatório Power BI existente |
| `Dados_Projetos-main.zip` | Pacote compactado de dados disponibilizado no projeto |
| `docs/METODOLOGIA.md` | Fonte, escopo, critérios de validação e metodologia de análise |

### Fonte dos dados

- **Publicador:** Ministério do Turismo, com dados administrativos cedidos pela Polícia Federal.
- **Conjunto de dados:** Estimativas de chegadas de turistas internacionais ao Brasil.
- **Portal:** [dados.gov.br — conjunto de dados](https://dados.gov.br/dados/conjuntos-dados/estimativas-de-chegadas-de-turistas-internacionais-ao-brasil)
- **Licença informada no catálogo:** Open Data Commons Open Database License (ODbL).
- **Periodicidade de atualização informada:** anual.
- **Última alteração de metadados indicada no catálogo consultado pelo projeto:** 09/09/2024.
- **Última alteração de arquivo indicada no catálogo consultado pelo projeto:** 26/05/2025.

O conjunto descreve estimativas de chegadas de turistas internacionais — incluindo estrangeiros e brasileiros residentes no exterior — desagregadas por país de residência permanente, mês e via de acesso.

Segundo a descrição do publicador, os registros administrativos de migração passam por tratamento estatístico alinhado às Recomendações Internacionais de Estatísticas de Turismo da Organização Mundial do Turismo. A variável de interesse é país de residência permanente, não necessariamente nacionalidade.

### Escopo analítico

A análise foi concebida para explorar três dimensões centrais:

1. **Temporal:** evolução mensal e possíveis padrões sazonais.
2. **Geográfica:** país de residência permanente dos visitantes.
3. **Logística:** via de acesso ao território brasileiro.

A unidade de análise, o período efetivamente coberto, a granularidade final e as regras de agregação precisam ser confirmados nos arquivos de dados e no modelo Power BI antes da publicação de resultados.

### Metodologia e qualidade

O processo de validação deverá contemplar:

- inspeção dos arquivos originais e identificação das colunas;
- verificação de tipos de dados, datas, categorias e valores ausentes;
- identificação de duplicidades e registros fora do escopo;
- conferência de totais e consistência entre dimensões;
- documentação das transformações realizadas no Power Query;
- revisão das relações do modelo e das medidas DAX;
- comparação de totais selecionados com a fonte pública.

Os procedimentos e pendências estão descritos em [docs/METODOLOGIA.md](docs/METODOLOGIA.md).

### Como visualizar

1. Baixe o arquivo `Projeto-tursm.pbix` neste repositório.
2. Abra-o no Microsoft Power BI Desktop.
3. Caso o Power BI solicite atualização de caminhos de origem, ajuste as conexões para os arquivos de dados disponíveis localmente.

> A experiência de abertura e atualização ainda precisa ser testada em um ambiente independente. Não há, nesta versão da documentação, afirmação de que o relatório seja totalmente reproduzível sem ajustes.

### Status de validação

- [x] Repositório e arquivos principais identificados.
- [x] Fonte pública e descrição geral do conjunto documentadas.
- [ ] Estrutura interna do pacote de dados inspecionada.
- [ ] Período e granularidade efetivos confirmados.
- [ ] Modelo de dados e medidas DAX auditados.
- [ ] Indicadores e resultados conferidos com a fonte.
- [ ] Capturas de tela do relatório adicionadas.
- [ ] Processo de atualização reproduzido em outro ambiente.

### Limitações

Este README documenta o escopo e a origem declarada dos dados, mas não apresenta conclusões quantitativas. Resultados, recomendações e afirmações sobre tendências só serão incluídos após a inspeção dos dados e a validação do relatório.

---

<a name="english"></a>
## 🇺🇸 English

### Overview

A Business Intelligence project focused on international tourist arrivals to Brazil, designed to turn public tourism data into useful information for monitoring, planning and decision-making.

The repository includes an existing Power BI report and a compressed data package associated with a public dataset published by Brazil's Ministry of Tourism. This documentation distinguishes verified source information from items that still require direct validation in the data files and report model.

### Business objective

Build an analytical view of inbound international tourism to Brazil and investigate:

- How arrival volumes change over time.
- Which countries of permanent residence account for the largest shares.
- How arrivals are distributed across air, land, sea and river access.
- Whether seasonal patterns or meaningful changes in the composition of arrivals can be identified.

These are research questions, not findings already established by the project.

### Repository contents

| File | Description |
|---|---|
| `Projeto-tursm.pbix` | Existing Power BI report |
| `Dados_Projetos-main.zip` | Compressed data package included in the project |
| `docs/METODOLOGIA.md` | Source, scope, validation criteria and analytical methodology |

### Data source

- **Publisher:** Brazil's Ministry of Tourism, using administrative migration records provided by the Federal Police.
- **Dataset:** Estimates of international tourist arrivals to Brazil.
- **Portal:** [dados.gov.br — dataset](https://dados.gov.br/dados/conjuntos-dados/estimativas-de-chegadas-de-turistas-internacionais-ao-brasil)
- **License stated in the catalog:** Open Data Commons Open Database License (ODbL).
- **Update frequency stated in the catalog:** annual.

The dataset describes estimated arrivals of international tourists, including foreign visitors and Brazilians residing abroad, broken down by country of permanent residence, month and mode of access.

The publisher's description states that administrative migration records undergo statistical processing aligned with the UN World Tourism Organization's International Recommendations for Tourism Statistics. Permanent country of residence should not be treated as interchangeable with nationality.

### Analytical scope

The project is structured around three dimensions:

1. **Time:** monthly evolution and potential seasonality.
2. **Geography:** visitors' country of permanent residence.
3. **Access:** mode of entry into Brazil.

The actual observation period, final grain and aggregation rules must be confirmed against the source files and Power BI model before quantitative findings are published.

### Validation and limitations

The next validation stage covers source-file inspection, data quality checks, Power Query transformations, model relationships, DAX measures, reconciliation against public-source totals and independent refresh testing.

No quantitative findings or recommendations are claimed in this version until those checks are complete.

---

## Próxima etapa

Para concluir a auditoria técnica, é necessário inspecionar o conteúdo de `Dados_Projetos-main.zip` e o modelo `Projeto-tursm.pbix`. A documentação será atualizada à medida que período, campos, transformações, medidas e resultados forem efetivamente verificados.
