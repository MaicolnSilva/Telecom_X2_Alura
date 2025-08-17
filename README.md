# 📊 Telecom X - Parte 2: Previsão de Churn

## 🎯 Propósito da Análise

O objetivo principal deste projeto é desenvolver um modelo preditivo capaz de identificar clientes com alta probabilidade de churn (cancelamento de serviço) na empresa de telecomunicações Telecom X. Através da análise de diversas variáveis relacionadas ao comportamento e características dos clientes, buscamos prever o churn e fornecer insights acionáveis para a criação de estratégias de retenção eficazes. A previsão de churn é crucial para empresas de telecomunicações, pois a retenção de clientes existentes é geralmente mais econômica do que a aquisição de novos.

## 📁 Estrutura do Projeto

O projeto está organizado da seguinte forma:

- `Telecom 2 finalizado.ipynb`: Este é o notebook principal do projeto, contendo todo o código para a preparação dos dados, análise exploratória, modelagem de machine learning e avaliação dos resultados.
- `dados_tratados.csv`: Este arquivo CSV contém o dataset utilizado na análise, já pré-processado e pronto para ser carregado no notebook. Ele é carregado diretamente de um repositório GitHub para facilitar a execução no Google Colab.
- `README.md`: Este arquivo, que você está lendo agora, fornece uma visão geral do projeto, sua estrutura, metodologia e instruções de uso.

## 🛠️ Descrição do Processo de Preparação dos Dados

A preparação dos dados é uma etapa fundamental para garantir a qualidade e a adequação do dataset para a modelagem preditiva. O processo envolveu as seguintes fases:

### 🏷️ Classificação das Variáveis

As variáveis do dataset foram classificadas em dois tipos principais para tratamento adequado:

- **Variáveis Categóricas**: Representam categorias ou grupos (ex: `gender`, `internet_service`, `contract`, `payment_method`). Estas variáveis precisam ser convertidas em um formato numérico para serem utilizadas pelos algoritmos de machine learning.
- **Variáveis Numéricas**: Representam quantidades mensuráveis (ex: `tenure`, `monthly_charges`, `total_charges`, `contas_diarias`). Algumas dessas variáveis podem precisar de normalização para garantir que não haja um viés devido a diferentes escalas.

### 🔄 Etapas de Normalização e Codificação

Para preparar as variáveis para o modelo, foram aplicadas as seguintes transformações:

- **One-Hot Encoding**: As variáveis categóricas foram convertidas em um formato numérico usando One-Hot Encoding. Isso cria novas colunas binárias para cada categoria única, evitando que o modelo interprete categorias como tendo uma ordem hierárquica (o que não é o caso).
- **Standard Scaling**: As variáveis numéricas foram normalizadas usando Standard Scaling. Este método padroniza as features, removendo a média e escalando para a variância unitária. Isso é importante para algoritmos que são sensíveis à escala das features, como Regressão Logística e SVM, garantindo que todas as features contribuam igualmente para o modelo.

### 📊 Separação dos Dados em Conjuntos de Treino e Teste

Após a preparação, o dataset foi dividido em dois conjuntos:

- **Conjunto de Treino (80%)**: Utilizado para treinar os modelos de machine learning. Os modelos aprendem os padrões e relações nos dados a partir deste conjunto.
- **Conjunto de Teste (20%)**: Utilizado para avaliar o desempenho dos modelos treinados em dados não vistos. Isso garante uma avaliação imparcial da capacidade de generalização do modelo, evitando overfitting.

A divisão foi realizada de forma estratificada (`stratify=target`) para garantir que a proporção da variável `churn` (nossa variável alvo) seja mantida tanto no conjunto de treino quanto no de teste. Isso é crucial em datasets desbalanceados, como é comum em problemas de churn, onde a classe de não-churn é geralmente majoritária.

## 🧠 Justificativas para as Escolhas Feitas Durante a Modelagem

Durante a fase de modelagem, diversas escolhas foram feitas para otimizar a performance e a interpretabilidade do modelo:

- **Seleção de Modelos**: Foram avaliados múltiplos algoritmos de classificação (Regressão Logística, Random Forest, Gradient Boosting, SVM) para identificar qual deles melhor se adapta ao problema de previsão de churn. Cada modelo possui características distintas que podem ser mais ou menos adequadas dependendo da natureza dos dados.
- **Métricas de Avaliação**: Além da acurácia, foram utilizadas métricas como Precisão, Recall, F1-Score e AUC-ROC. Em problemas de churn, onde o desbalanceamento de classes é comum, a acurácia pode ser enganosa. Métricas como Recall (capacidade de identificar todos os clientes que de fato cancelaram) e AUC-ROC (capacidade de distinguir entre classes) são mais informativas para avaliar a performance do modelo em identificar a classe minoritária (churn).
- **Otimização de Hiperparâmetros**: Embora não detalhado explicitamente no notebook, a otimização de hiperparâmetros (por exemplo, usando `GridSearchCV` ou `RandomizedSearchCV`) é uma prática recomendada para ajustar os modelos e extrair o máximo de seu potencial. Isso envolve testar diferentes combinações de parâmetros para encontrar a configuração ideal para cada algoritmo.

## 📈 Exemplos de Gráficos e Insights Obtidos Durante a Análise Exploratória de Dados (EDA)

A Análise Exploratória de Dados (EDA) revelou diversos insights importantes sobre os fatores que influenciam o churn. Alguns exemplos de visualizações e insights incluem:

- **Distribuição de Churn**: Gráficos de barras e pizza mostraram a proporção de clientes que cancelaram o serviço versus os que permaneceram. Isso evidenciou o desbalanceamento da classe de churn no dataset.
- **Churn por Tipo de Contrato**: A análise revelou que clientes com contratos mensais (`Month-to-month`) apresentam uma taxa de churn significativamente maior em comparação com clientes com contratos de um ou dois anos. Isso sugere que a fidelização através de contratos de longo prazo é uma estratégia eficaz.
- **Churn por Método de Pagamento**: Clientes que utilizam `Electronic check` como método de pagamento tendem a ter uma taxa de churn mais alta. Isso pode indicar problemas na experiência de pagamento ou insatisfação geral com o serviço entre esses clientes.
- **Tenure vs. Churn**: Boxplots comparando o tempo de permanência (`tenure`) entre clientes que cancelaram e os que não cancelaram mostraram que clientes que dão churn geralmente têm um tempo de permanência menor. Isso ressalta a importância de estratégias de retenção nos primeiros meses de serviço.
- **Matriz de Correlação**: Um heatmap da matriz de correlação entre as variáveis numéricas ajudou a identificar relações entre as features, como a correlação negativa entre `tenure` e `monthly_charges` com `churn`, e a correlação positiva entre `total_charges` e `tenure`.

Esses insights foram cruciais para entender o problema e guiar as escolhas de modelagem, além de fornecer informações valiosas para as recomendações estratégicas.

## 🚀 Instruções para Executar o Notebook

Para executar o notebook `Telecom 2 finalizado.ipynb` no Google Colab, siga os passos abaixo:

1.  **Acessar o Google Colab**: Abra o Google Colab em seu navegador (necessário ter uma conta Google).
2.  **Abrir o Notebook**: No Colab, clique em `File` > `Upload notebook` e selecione o arquivo `Telecom 2 finalizado.ipynb` do seu computador. Alternativamente, você pode abrir diretamente do GitHub clicando no badge "Open In Colab" no início deste README ou no próprio notebook.
3.  **Instalar Bibliotecas (se necessário)**: O notebook utiliza bibliotecas comuns de Python para ciência de dados (pandas, numpy, scikit-learn, matplotlib, seaborn, plotly). O Google Colab já vem com a maioria delas pré-instaladas. Caso alguma biblioteca esteja faltando, você pode instalá-la executando a seguinte célula de código no notebook:
    ```python
    !pip install pandas numpy scikit-learn matplotlib seaborn plotly
    ```
4.  **Executar as Células**: Execute as células do notebook sequencialmente. Você pode fazer isso clicando em `Runtime` > `Run all` ou executando cada célula individualmente (`Shift + Enter`).
5.  **Carregar os Dados**: A célula de carregamento de dados já aponta para o arquivo `dados_tratados.csv` hospedado no GitHub, então não é necessário fazer o download manual do CSV. Certifique-se de que sua conexão com a internet esteja ativa.

Ao final da execução, o notebook terá treinado os modelos, gerado as visualizações e salvo os resultados e o melhor modelo em arquivos locais no ambiente do Colab, que podem ser baixados se desejado.

