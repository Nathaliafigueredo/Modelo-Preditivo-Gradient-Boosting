# 🚀 Previsão de Sucesso de Startups

Este projeto tem como objetivo desenvolver um modelo de **classificação binária** capaz de prever se uma startup tem maior probabilidade de se tornar bem-sucedida ou não. A ideia é auxiliar aceleradoras e investidores a tomarem decisões estratégicas mais eficientes.


## Estrutura do Projeto

- **notebook.ipynb** → Notebook principal com análise, tratamento de dados e modelagem.
- **train.csv** → Dados de treino (923 linhas, 32 colunas).
- **test.csv** → Dados de teste.
- **sample_submission.csv** → Exemplo de submissão no formato correto.


## Informações do Dataset

Principais variáveis disponíveis:

- `age_first_funding_year` → Anos até o primeiro investimento.
- `funding_rounds` → Número de rodadas de captação.
- `funding_total_usd` → Valor total captado (USD).
- `milestones` → Contagem de marcos relevantes.
- `avg_participants` → Média de investidores por rodada.
- `is_CA`, `is_NY`, `is_MA`, `is_TX` → Localização da startup.
- `category_code` → Setor principal da startup.
- `has_VC`, `has_angel`, `has_roundA`, `has_roundB`, ... → Indicadores de investimento.

**Target:** sucesso ou insucesso da startup (variável binária).


## Tecnologias Utilizadas

- **Python 3.x**
- **Pandas / NumPy** → Manipulação de dados
- **Matplotlib / Seaborn** → Visualização de dados
- **Scikit-learn** → Pré-processamento, pipelines e modelagem
- **Gradient Boosting** → Algoritmo principal de classificação
- **GridSearchCV** → Busca de hiperparâmetros



## Pipeline do Modelo

1. **Pré-processamento:**
   - Tratamento de valores ausentes (`SimpleImputer`).
   - Padronização de variáveis (`StandardScaler`).
   - Codificação de variáveis categóricas.
  
2. **Exploração  da base de dados**
   - Exporação de estatística descritiva
   - Gráficos de análise da relação entre variáveis
   - Hipóteses de fatores que influênciam no sucesso das Startups
     
4. **Divisão dos dados:**
   - Treino e validação com `train_test_split`.

5. **Modelagem:**
   - Classificador **Gradient Boosting**.
   - Ajuste de hiperparâmetros com **GridSearchCV**.

6. **Avaliação:**
   - Acurácia
   - AUC
   - Matriz de confusão
   - Relatório de classificação


## Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/usuario/repositorio.git
   cd repositorio

2. Instale as dependências:

    ```bash
    pip install -r requirements.txt
    ```

3. Abra o notebook:
    ```bash
    jupyter notebook notebook.ipynb
    ```



  ## Resultados Esperados
  
  Melhor entendimento dos fatores que influenciam o sucesso de startups.
  
  Modelo com boa capacidade preditiva para apoiar decisões de investimento.
  
  Possibilidade de expansão com outros algoritmos e feature engineering.
  
  
  
  ## Próximos Passos
  
  Comparar Gradient Boosting com outros modelos (XGBoost, Random Forest, etc.).
      
  Criar dashboard para visualização interativa dos resultados.
  
  
  
  ## 👨‍💻 Autor
  
  Projeto desenvolvido por [Nathalia Pires de Figueredo](https://www.linkedin.com/in/nathaliafigueredo/)
  
  
