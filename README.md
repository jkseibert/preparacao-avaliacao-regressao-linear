# Preparação de Dados e Regressão Linear com PySpark

Projeto de preparação de dados e modelagem preditiva com **Apache Spark (PySpark)**, usando um dataset de vídeos de rede social para estimar a quantidade de comentários de um vídeo a partir de suas métricas de engajamento.

## Problema

Nem todos os vídeos do dataset possuem a informação de quantidade de comentários. O objetivo é **preparar os dados e treinar um modelo de regressão linear** capaz de estimar esse valor a partir de variáveis como curtidas, visualizações e características da publicação.

## Dados

- Dataset de vídeos em formato **Parquet** (`videos-tratados.snappy.parquet`), com campos como título, data de publicação, palavra-chave, curtidas, comentários, visualizações, interação e sentimento dos comentários.
- Após a preparação, o dataset tratado é salvo novamente em Parquet (`videos-preparados-parquet`), pronto para etapas seguintes de modelagem.

## Método

1. **Enriquecimento**: criação da coluna `Month` a partir da data de publicação e indexação da palavra-chave (`Keyword Index`) com `StringIndexer`.
2. **Vetorização**: montagem do vetor de features (`Likes`, `Views`, `Year`, `Month`, `Keyword Index`) com `VectorAssembler`.
3. **Normalização** das features com `MinMaxScaler` (após tratamento de valores nulos).
4. **Redução de dimensionalidade** com PCA (de 5 para 1 componente) para análise da estrutura dos dados.
5. **Divisão treino/teste** de 80/20 (14.789 registros de treino e 3.620 de teste).
6. **Regressão linear** para estimar o número de comentários, avaliada com RMSE e R².

## Resultados

- **R² = 0,66**: o modelo explica cerca de 66% da variação na quantidade de comentários.
- **RMSE ≈ 25.370 comentários**, refletindo a grande dispersão típica de métricas de engajamento em redes sociais (vídeos virais distorcem a escala).

## Ferramentas

Python · PySpark (Spark SQL e MLlib) · Parquet · Jupyter Notebook (Google Colab)

## Como executar

Abra o notebook `preparacao.ipynb` no Google Colab, monte o Google Drive com o arquivo `videos-tratados.snappy.parquet` e execute as células em ordem.
