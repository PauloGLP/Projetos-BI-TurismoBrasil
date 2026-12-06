# Metodologia e plano de validação

## 1. Identificação da fonte

| Campo | Informação documentada |
|---|---|
| Publicador | Ministério do Turismo |
| Origem administrativa | Registros de migração coletados em postos de fronteira e cedidos pela Polícia Federal |
| Conjunto | Estimativas de chegadas de turistas internacionais ao Brasil |
| Portal | https://dados.gov.br/dados/conjuntos-dados/estimativas-de-chegadas-de-turistas-internacionais-ao-brasil |
| Licença indicada no catálogo | Open Data Commons Open Database License (ODbL) |
| Frequência de atualização indicada | Anual |
| Alteração de metadados indicada no README original | 09/09/2024 |
| Alteração de arquivo indicada no README original | 26/05/2025 |

As datas acima foram transcritas da documentação que já existia no repositório. Devem ser reconfirmadas no catálogo antes de uma atualização formal do projeto.

## 2. Definição conceitual

A fonte descreve estimativas de chegadas de turistas internacionais, incluindo estrangeiros e brasileiros residentes no exterior. As dimensões declaradas são:

- país de residência permanente;
- mês;
- via de acesso: aérea, terrestre, marítima ou fluvial.

A descrição do publicador informa que os registros administrativos são tratados estatisticamente com referência às Recomendações Internacionais de Estatísticas de Turismo (2008), da Organização Mundial do Turismo.

**Cuidado conceitual:** país de residência permanente não é sinônimo de nacionalidade. A análise deve preservar a definição da fonte.

## 3. Perguntas de negócio

As seguintes perguntas orientam a exploração, mas ainda não constituem conclusões:

1. Qual é a evolução temporal das chegadas internacionais?
2. Quais países de residência concentram maior participação?
3. Como a composição por via de acesso varia ao longo do tempo?
4. Há sazonalidade consistente?
5. Quais mudanças de composição merecem investigação adicional?

## 4. Plano de preparação e qualidade dos dados

A execução deve registrar evidências para cada etapa:

| Etapa | Verificação | Evidência esperada |
|---|---|---|
| Inventário | Listar arquivos, formatos e tamanhos | Inventário do pacote |
| Estrutura | Identificar colunas e tipos | Dicionário de dados |
| Temporal | Confirmar formato, intervalo e continuidade das datas | Perfil temporal |
| Categorias | Padronizar países e vias sem alterar o significado original | Regras de padronização |
| Integridade | Avaliar nulos, duplicidades e valores inválidos | Relatório de qualidade |
| Agregação | Confirmar a granularidade e as regras de soma | Regra de negócio documentada |
| Reconciliação | Comparar totais selecionados com a fonte | Evidência de conferência |
| Modelo | Revisar tabelas, chaves e cardinalidades | Diagrama do modelo |
| Medidas | Conferir fórmulas DAX e contexto de filtro | Catálogo de medidas |
| Reprodutibilidade | Atualizar o relatório em outro ambiente | Passo a passo testado |

Nenhuma transformação deve ser presumida antes de inspecionar os arquivos reais.

## 5. Indicadores candidatos

Os indicadores abaixo são candidatos para avaliação após a confirmação dos campos e da granularidade:

- chegadas totais no período;
- variação percentual em relação ao período anterior;
- participação percentual por país de residência;
- participação percentual por via de acesso;
- comparação entre períodos equivalentes;
- concentração das chegadas nos principais países de residência.

A definição matemática de cada indicador deverá explicitar numerador, denominador, período, filtros e tratamento de valores ausentes. Não calcular variações quando a base de comparação for zero ou inexistente sem uma regra explícita.

## 6. Regras para interpretação

- Uma chegada representa um evento de chegada conforme a metodologia da fonte; não deve ser automaticamente interpretada como pessoa única.
- Não inferir gasto turístico, permanência, motivação da viagem ou perfil demográfico se essas variáveis não estiverem na base.
- Não atribuir causalidade a variações temporais apenas com base em séries descritivas.
- Distinguir valores absolutos de participação percentual.
- Registrar revisões e mudanças metodológicas da fonte que afetem comparabilidade histórica.
- Evitar comparar períodos incompletos com períodos completos sem ajuste e aviso explícito.

## 7. Pendências técnicas

- [ ] Extrair e inventariar `Dados_Projetos-main.zip`.
- [ ] Confirmar nomes de arquivos, colunas, tipos e período.
- [ ] Construir dicionário de dados com definições e exemplos.
- [ ] Auditar etapas do Power Query.
- [ ] Auditar relacionamentos e cardinalidades do modelo.
- [ ] Inventariar medidas DAX e validar resultados.
- [ ] Reconciliar totais com a publicação oficial.
- [ ] Registrar limitações e eventuais quebras de série.
- [ ] Testar atualização em ambiente independente.
- [ ] Adicionar imagens do relatório e conclusões baseadas em evidências.

## 8. Critério de conclusão

O projeto estará pronto para apresentação como case de portfólio quando outra pessoa conseguir:

1. entender o problema e a origem dos dados;
2. identificar o período, a granularidade e as definições das métricas;
3. abrir o relatório ou reproduzir a atualização com instruções claras;
4. rastrear as transformações e medidas principais;
5. verificar os resultados e compreender as limitações.

Até lá, o projeto deve ser apresentado como uma análise em validação, e não como uma solução analítica integralmente auditada.
