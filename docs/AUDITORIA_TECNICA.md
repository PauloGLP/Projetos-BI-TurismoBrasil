# Auditoria técnica — Turismo Internacional no Brasil

**Auditoria realizada em 06/12/2026.** Escopo: dois arquivos PBIX, INFO.docx, planilha auxiliar de países/UFs, script Python ISO e referência de ícones.

> **Limitação:** foi possível inspecionar a estrutura ZIP do PBIX, Layout, consultas semânticas dos visuais e diagrama de tabelas. Não foi possível extrair com segurança o modelo tabular binário, linhas do modelo, expressões M completas, relacionamentos físicos ou fórmulas DAX. Esses itens não são considerados validados.

## 1. Arquivos e versões

Foram inspecionados:
- `Projeto-tursm.pbix` — metadado de criação a partir da release 2025.06.
- `Projeto-tursm (2).pbix` — metadado de criação a partir da release 2026.03.
- `INFO.docx` — descrição do conjunto e regras de padronização.
- `todos_paises_codigo_iso.xlsx` — abas `Paises` e `EstadosBrasileiros`.
- `anexo1_Paises e CódigosPython.txt` — script com códigos ISO.
- `Figuras.txt` — contém apenas uma URL de busca no Flaticon.

Os dois PBIX apresentam consultas semânticas principais equivalentes e os mesmos visuais centrais. O arquivo com sufixo `(2)` parece ser a versão mais recente pelo metadado, mas isso não comprova atualização dos dados nem funcionamento. Recomenda-se usá-lo como candidato principal até abrir e atualizar no Power BI Desktop.

## 2. Fonte e semântica

A documentação identifica o conjunto do Ministério do Turismo “Estimativas de chegadas de turistas internacionais ao Brasil”, baseado em registros administrativos de migração cedidos pela Polícia Federal e tratados conforme as Recomendações Internacionais de Estatísticas de Turismo (2008).

A base inclui turistas estrangeiros e brasileiros residentes no exterior, por país de residência permanente, mês e via de acesso. Portanto:
- **País de residência permanente não é nacionalidade.**
- A métrica é **chegadas estimadas**, não necessariamente pessoas únicas.
- Não se deve inferir gastos, permanência, motivo da viagem ou perfil demográfico sem variáveis adicionais.
- O INFO informa licença ODbL e atualização anual.
- O INFO registra padronização de “Aérea” para “Aéreo” e “Marítima” para “Marítimo”. Essas regras devem existir como etapas rastreáveis no Power Query ou tabela de mapeamento.

Fonte indicada: https://dados.gov.br/dados/conjuntos-dados/estimativas-de-chegadas-de-turistas-internacionais-ao-brasil

## 3. Auditoria da planilha de países

Resultado da planilha original:
- 237 registros e 237 nomes distintos;
- 204 códigos ISO Alpha-2 distintos;
- 1 código ausente: Namíbia;
- 32 grupos de códigos repetidos por nomes em idiomas/variantes diferentes;
- nenhum código preenchido inválido na comparação com o catálogo ISO disponível via `pycountry`.

O script Python fornecido contém 193 códigos distintos e inclui Namíbia = `NA`. A planilha, portanto, não é equivalente ao script: contém 12 códigos que não aparecem no script e estava sem o código da Namíbia.

### Correção em arquivo derivado
Foi criado um arquivo revisado, preservando as abas originais e adicionando:
- `Paises_Canonicos`: uma linha por código, 205 códigos únicos;
- `Aliases_Paises`: nomes alternativos associados ao código e ao nome canônico;
- `Auditoria`: contagens e verificações;
- código `NA` preenchido para Namíbia.

**Regra de modelagem:** não usar a aba original `Paises` como dimensão do lado “um” de relacionamento por código ISO, pois há códigos repetidos. Usar `Paises_Canonicos` como dimensão única e aliases para normalização.

[Arquivo revisado de países e códigos ISO](sandbox:/mnt/data/todos_paises_codigo_iso_revisado.xlsx)

## 4. Estados brasileiros

A aba `EstadosBrasileiros` contém 27 UFs distintas, correspondentes às 27 unidades federativas, sem duplicidades ou ausências. A coluna Região está preenchida. A estrutura passou na verificação de completude.

Isso não comprova que a atribuição estadual na tabela principal esteja correta. A origem e a regra de atribuição de UF precisam ser verificadas na base principal.

## 5. Estrutura do PBIX e visuais

O diagrama de modelo mostra cinco tabelas: `Projeto - Turismo`, `Medidas`, `EstadosBR`, `Paises` e `BandeirasEstados`.

Os visuais consultam campos como `Mês`, `cod mes`, `ano`, `País`, `Continente`, `Via`, `UF`, `BandeiraURL`, `URL_Bandeira` e as medidas `ChegadasTuristas` e `Média Geral por Ano`.

### Visuais observados na versão mais recente candidata
**Página Painel:** colunas por mês, linha histórica por ano, KPI de média anual, mapa e tabela por UF, rosca por continente, tabela por país, funil por via, cartão de total e segmentador de ano.

**Página Via de Chegada:** segmentador por via, árvore de decomposição por país/UF, mapa por continente/país e treemap por continente.

### Correções editoriais e analíticas recomendadas
| Atual | Problema | Recomendação |
|---|---|---|
| “Estamos Brasileiros que mais recebem turistas” | Erro de redação e conceito pouco claro | “Estados brasileiros com mais chegadas registradas” |
| Mapa e tabela estadual com mesmo título | Redundância | Diferenciar “Distribuição por UF” e “Ranking por UF” |
| Rosca intitulada “Histórico ... por ano” | Consulta usa Continente | “Participação das chegadas por continente” |
| “Total Turistas no Périodo” | Erro ortográfico e conceito impreciso | “Total de chegadas no período selecionado” |
| “Média Geral por Ano” | Definição da média pouco explícita | “Média anual de chegadas”, com tooltip metodológico |
| Funil por tipo de via | Via é categoria nominal, não etapa sequencial | Preferir barras horizontais ordenadas |

Os títulos são propostas editoriais; validar a semântica da medida e dos campos antes de aplicá-los.

## 6. Verificações ainda necessárias no Power BI Desktop

As consultas visíveis referenciam `ChegadasTuristas` e `Média Geral por Ano`, mas as fórmulas DAX não foram extraídas. É necessário conferir:
1. fórmula e contexto de filtro de `ChegadasTuristas`;
2. definição do denominador da média anual;
3. resposta do cartão ao filtro de ano;
4. ordenação de mês por `cod mes`;
5. tratamento de anos incompletos e comparação temporal;
6. propagação de filtro por via;
7. cardinalidade e direção dos relacionamentos;
8. risco de multiplicação de linhas em país, UF e bandeiras;
9. validade e licença das URLs de bandeiras;
10. reconciliação dos totais com a fonte oficial em recortes independentes.

O arquivo `Figuras.txt` não contém ícones, apenas uma busca no Flaticon. Não há evidência de licença ou atribuição dos ativos.

## 7. Plano priorizado

### Dados
- [x] Corrigir código ausente da Namíbia em arquivo derivado.
- [x] Criar dimensão canônica e tabela de aliases.
- [x] Validar as 27 UFs.
- [ ] Inspecionar e perfilar a base principal do ZIP.
- [ ] Verificar países sem correspondência e granularidade real.
- [ ] Confirmar período, nulos, duplicidades e regras de agregação.

### Modelo e medidas
- [ ] Exportar relações e cardinalidades.
- [ ] Extrair medidas DAX completas.
- [ ] Inspecionar etapas M do Power Query.
- [ ] Testar filtros e interações.
- [ ] Reconciliar totais com a fonte.

### Relatório
- [ ] Aplicar correções editoriais no Power BI.
- [ ] Substituir funil por barras para comparar vias.
- [ ] Documentar média anual e tooltips.
- [ ] Adicionar capturas reais após validação.

### Reprodutibilidade
- [ ] Abrir e atualizar a versão mais recente candidata no Power BI Desktop.
- [ ] Confirmar caminhos das fontes.
- [ ] Registrar versão e instruções de atualização.
- [ ] Testar em ambiente independente.

## 8. Conclusão

A auditoria encontrou e corrigiu um problema real na tabela auxiliar de países e identificou problemas de nomenclatura e adequação de alguns visuais. A estrutura do relatório e os campos consultados foram inspecionados.

**O projeto ainda não pode ser declarado tecnicamente validado.** Permanecem pendentes a inspeção da base principal, expressões M e DAX, relacionamentos, reconciliação de totais e teste de atualização. Não foram publicados insights quantitativos porque os valores do modelo não puderam ser extraídos com segurança.

## 9. Próximos insumos

O ZIP de dados citado no repositório original não foi anexado nesta etapa. É necessário anexar `Dados_Projetos-main.zip` para perfilar os dados e conferir resultados.

Para concluir a auditoria do modelo, abrir o PBIX no Power BI Desktop e exportar as consultas M, medidas DAX e relações, ou fornecer capturas legíveis dessas telas.
