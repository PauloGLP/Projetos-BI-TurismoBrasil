# Auditoria técnica — Turismo Internacional no Brasil

**Data da auditoria:** 06/12/2026  
**Status:** auditoria parcial; o relatório foi inspecionado estruturalmente, mas o modelo tabular e a base-fonte ainda não puderam ser validados integralmente.

## 1. Arquivos efetivamente inspecionados

| Arquivo | Inspeção realizada | Resultado |
|---|---|---|
| `Projeto-tursm.pbix` | Estrutura interna do pacote PBIX e `Report/Layout` | 2 páginas; 16 visuais na primeira e 4 na segunda |
| `Projeto-tursm (2).pbix` | Estrutura interna do pacote PBIX e `Report/Layout` | 2 páginas; 16 visuais na primeira e 10 na segunda |
| `INFO.docx` | Texto e documentação da fonte | Confirma a descrição oficial do conjunto e duas padronizações documentadas |
| `anexo1_Paises e CódigosPython.txt` | Código Python | Lista de 193 pares país/código, sem duplicidades no código fornecido |
| `todos_paises_codigo_iso.xlsx` | Planilhas `Paises` e `EstadosBrasileiros` | 237 linhas de países e 27 UFs |
| `Figuras.txt` | Conteúdo textual | Contém somente uma URL de busca do Flaticon, não os arquivos de imagem |

Os dois PBIX são arquivos estruturados válidos. O arquivo com sufixo `(2)` possui uma segunda página mais desenvolvida (10 visuais, contra 4 na outra cópia). Isso não comprova, por si só, qual é a versão mais recente ou qual deve ser publicada como definitiva.

## 2. O que o relatório Power BI permite confirmar

Os arquivos de layout mostram duas páginas:

- `Painel`;
- `Via de Chegada`.

Os visuais consultam campos de três entidades identificáveis no relatório:

- `Projeto - Turismo`;
- `Medidas`;
- `BandeirasEstados`.

Entre os campos e medidas referenciados estão `ano`, `Mês`, `cod mes`, `País`, `Continente`, `Via`, `UF`, `BandeiraURL`, `URL_Bandeira`, `ChegadasTuristas` e `Média por Ano`.

Isso confirma a estrutura de campos usada pelos visuais, mas não comprova as fórmulas DAX, as relações, as cardinalidades, as etapas do Power Query ou a correção dos valores carregados.

## 3. Problemas encontrados no desenho do relatório

### Página Painel

1. **Título do gráfico de rosca:** o visual usa `Continente` e `ChegadasTuristas`, mas seu título é “Histórico Chegadas Turistas por ano”. O título não descreve o conteúdo. Sugestão: “Distribuição das chegadas por continente”.
2. **Gráfico de funil por via:** `Via` representa categorias de acesso (aérea, terrestre, marítima e fluvial), não etapas sequenciais de um processo. O funil sugere uma sequência que não existe. Recomenda-se gráfico de barras ou colunas.
3. **Mapa por UF:** o mapa usa somente `UF` como categoria, sem medida de chegadas no campo de valor. Assim, o visual não demonstra intensidade ou volume por estado.
4. **Título do mapa:** aparece como “Estamos Brasileiros que mais recebem turistas”. Há erro textual (“Estamos”); além disso, a interpretação de recebimento por UF precisa ser confirmada na fonte de dados.
5. **KPI “Média Geral por Ano”:** o layout associa `ChegadasTuristas` como indicador e `Média por Ano` como meta, com `ano` como tendência. É necessário conferir as fórmulas e a comparabilidade entre indicador e meta antes de manter essa configuração.
6. **Cartão de total:** o título “Total Turistas no Périodo” contém erro de acentuação/grafia e deveria usar o conceito de chegadas, não sugerir necessariamente pessoas únicas. Sugestão: “Total de chegadas no período”.
7. **Gráfico mensal:** título atual “Distribuição Mensal Chegadas Turistas por ano” pode ser aprimorado para “Chegadas mensais de turistas internacionais, por ano”.

### Página Via de Chegada

1. O mapa utiliza `País` e `Continente`, com filtro fixo para `América do Sul`, mas não referencia a medida `ChegadasTuristas`. Portanto, o mapa não está configurado como representação quantitativa do volume de chegadas.
2. A árvore de decomposição analisa `ChegadasTuristas` por `UF` e `País`. O uso de `UF` precisa ser validado, pois a descrição oficial consultada não lista UF como dimensão do conjunto.
3. O treemap por `Continente` e `ChegadasTuristas` repete parte da análise já apresentada no gráfico de rosca da primeira página. É necessário justificar a redundância ou substituir o visual por uma análise complementar.
4. Os títulos dos visuais desta página não estão configurados de forma clara no layout inspecionado.

### Layout geral

As duas páginas estão configuradas em 1800 × 1800, proporção quadrada. O relatório é muito alto e tende a exigir rolagem. Para um portfólio, recomendo redesenhar em formato 16:9 ou dividir o conteúdo em páginas com foco analítico bem definido, evitando tabelas e mapas excessivamente grandes.

## 4. Fonte oficial e coerência dimensional

A documentação entregue descreve o conjunto como estimativas de chegadas de turistas internacionais, incluindo estrangeiros e brasileiros residentes no exterior, desagregadas por:

- país de residência permanente;
- mês;
- via de acesso.

A documentação explica que os registros administrativos de migração são tratados estatisticamente e que nacionalidade é convertida em país de residência permanente. Portanto, o projeto deve usar “país de residência” e “chegadas”, evitando tratar os dados como contagem de pessoas únicas ou como nacionalidade.

**Ponto de validação:** a presença de `UF` nos visuais do PBIX não é explicada pela descrição da fonte fornecida. Pode existir outra fonte ou transformação, mas isso ainda não foi demonstrado. Não se deve publicar conclusões estaduais antes de identificar a origem, a definição e a granularidade dessa coluna.

## 5. Auditoria da referência de países e códigos ISO

### Planilha original

A aba `Paises` contém 237 linhas, mas apenas 204 códigos ISO Alpha-2 distintos. Os códigos repetidos aparecem associados a nomes em português e inglês; isso pode ser uma tabela de aliases, mas não deve ser usada diretamente como dimensão com uma linha por país.

Foi identificada uma linha de **Namíbia sem código**, embora o script Python fornecido contenha o código `NA`.

A aba `EstadosBrasileiros` contém 27 UFs distintas e sem duplicidade. A distribuição por região é: Norte 7, Nordeste 9, Centro-Oeste 4, Sudeste 4 e Sul 3.

### Script Python

O script entregue contém 193 pares país/código, sem nomes ou códigos duplicados. A lista inclui `NA` para Namíbia. A planilha original contém ainda 12 códigos adicionais válidos, associados a territórios/áreas que não aparecem no script.

### Correção entregue

Foi criado o arquivo `referencia_geografica_revisada.xlsx`, com quatro abas:

- `DimPais`: 205 códigos distintos, uma linha por código;
- `AliasPais`: os 237 nomes originais associados ao país canônico e ao código;
- `EstadosBrasileiros`: as 27 UFs;
- `Controle`: contagens e orientação de uso.

A linha de Namíbia foi corrigida para `NA`. A dimensão de países não tem códigos duplicados ou vazios. Todos os 205 códigos presentes foram verificados como códigos ISO Alpha-2 válidos; a lista não pretende representar necessariamente todos os códigos territoriais existentes no padrão ISO.

Também foi publicada a versão CSV da dimensão em `docs/DimPais_ISO_Alpha2.csv`.

**Regra de modelagem:** usar `DimPais` como dimensão com chave única. `AliasPais` é uma tabela auxiliar de correspondência de nomes; não deve ser ligada à fato como se também tivesse uma linha única por código.

## 6. Recursos visuais e direitos de uso

O arquivo `Figuras.txt` contém somente uma URL de pesquisa do Flaticon para “aereo”. Não identifica os ícones efetivamente usados, os arquivos baixados, os autores ou a licença/atribuição aplicável. Antes de publicar o PBIX e imagens do relatório, registrar a página de cada recurso e cumprir as condições de uso do respectivo ativo.

## 7. Limitações da auditoria atual

O pacote `Dados_Projetos-main.zip` do repositório ainda não foi disponibilizado como arquivo anexado nesta auditoria. O conector GitHub usado nesta etapa permite consultar arquivos de texto, mas não inspecionar o ZIP binário.

O conteúdo `DataModel` do PBIX está comprimido em XPress9. Foi possível inspecionar a estrutura do relatório e as referências de campos nos visuais, mas não decodificar o modelo tabular com as ferramentas disponíveis nesta sessão.

Por isso, permanecem **não auditados**:

- dados originais e sua granularidade;
- etapas e fórmulas do Power Query;
- relações, cardinalidades e direção de filtro;
- fórmulas DAX e medidas auxiliares;
- resultados numéricos exibidos nos visuais;
- reconciliação com a fonte oficial;
- atualização do PBIX em ambiente independente.

## 8. Próximas correções recomendadas no Power BI Desktop

1. Confirmar se `UF` pertence a uma fonte adicional e documentar sua origem; se não pertencer, remover os visuais estaduais.
2. Substituir o funil por barras/colunas para comparar vias de acesso.
3. Corrigir títulos e textos listados nesta auditoria.
4. Configurar mapas com uma medida quantitativa apropriada, caso a granularidade geográfica seja válida.
5. Revisar a semântica do KPI e a relação entre indicador, meta e tendência.
6. Reduzir redundância entre rosca e treemap.
7. Redesenhar as páginas para leitura em 16:9.
8. Validar relacionamentos e medidas com o conjunto de dados real.
9. Testar atualização do relatório em outro computador e documentar as fontes.

## 9. Critério para encerrar a auditoria

A auditoria só poderá ser considerada concluída depois que os dados-fonte forem inspecionados, o modelo tabular e as medidas forem validados, os visuais forem corrigidos e os resultados forem reconciliados com a fonte oficial. Esta documentação registra achados confirmados e separa explicitamente as pendências que ainda dependem do arquivo de dados e do Power BI Desktop.
