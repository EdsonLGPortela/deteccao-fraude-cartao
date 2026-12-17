# Detecção de Fraudes em Transações de Cartão de Crédito

## Visão geral

Este projeto desenvolve e compara modelos de classificação para identificar transações fraudulentas com cartão de crédito. O problema é altamente desbalanceado: fraudes são uma pequena fração das transações. Por isso, acurácia isolada não descreve bem o desempenho; Precision, Recall, F1 e métricas de Precision-Recall ajudam a avaliar os erros relevantes.

## Dataset

O notebook carrega o CSV diretamente desta URL: [creditcard.csv](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv). O conjunto original tem 284.807 transações e 31 colunas, incluindo a classe (`Class`): 284.315 legítimas e 492 fraudulentas. Essa diferença torna a identificação da classe minoritária especialmente desafiadora. O CSV não deve ser incluído neste projeto; o notebook faz o download durante a execução.

## Preparação dos dados

O notebook remove duplicatas exatas: das 284.807 linhas originais, 1.081 são removidas, restando 283.726. Em seguida, separa os dados de forma estratificada em treino e teste (80%/20%). Na etapa de otimização, uma parte do conjunto de treino é reservada para validação, também de forma estratificada; essa validação é usada na seleção do threshold. O notebook padroniza `Time` e `Amount` com `StandardScaler`. Não aplica transformação logarítmica a essas variáveis.

## Modelos e comparação

O notebook compara Regressão Logística, Random Forest e XGBoost. A tabela apresenta o relatório da classe fraude no conjunto de teste, usando as previsões padrão dos classificadores (threshold 0,5):

| Modelo | Precision | Recall | F1 |
|---|---:|---:|---:|
| Regressão Logística | 5,62% | 87,37% | 10,57% |
| Random Forest | 94,52% | 72,63% | 81,66% |
| XGBoost | 36,57% | 83,16% | 50,64% |

Os valores são os arredondamentos exibidos pelo `classification_report` salvo no notebook. A comparação mostra compromissos distintos entre encontrar fraudes e evitar falsos positivos.

**Ressalva:** durante o desenvolvimento, o conjunto de teste também foi utilizado em análises exploratórias. Portanto, esses resultados não representam uma avaliação completamente independente.

## Otimização

Para o Random Forest, o notebook monta um `Pipeline` com um `ColumnTransformer` que padroniza `Time` e `Amount` e mantém as demais variáveis. O `GridSearchCV` avalia combinações de hiperparâmetros em validação cruzada estratificada de cinco partições, usando `Average Precision` como critério de busca. A busca seleciona o estimador com melhor pontuação média entre as combinações testadas.

Depois, o threshold de classificação é avaliado separadamente na validação. Entre os sete valores testados (0,1 a 0,7), o threshold **0,6** teve o maior F1: **Precision de 92,75%, Recall de 84,21% e F1 de 88,28%**. Esse é o melhor resultado entre os thresholds avaliados nessa validação; não garante o mesmo desempenho em produção. A escolha operacional também depende dos custos de falsos positivos e falsos negativos.

## Explicabilidade com SHAP

O notebook usa SHAP para explicar o Random Forest otimizado. A análise global resume as contribuições médias das variáveis nas previsões, e a análise local examina contribuições para transações individuais. Nos gráficos globais, as variáveis de maior importância por média de |SHAP| incluem `V14`, `V4`, `V12`, `V3`, `V11` e `V10`.

Os gráficos Waterfall decompõem uma previsão individual: partem do valor-base do explainer, mostram como as variáveis deslocam a saída e chegam à probabilidade prevista. O notebook contém dois exemplos executados: uma transação legítima corretamente classificada e uma fraude corretamente classificada. SHAP explica o comportamento do modelo com base nos dados e variáveis fornecidos; não comprova causas reais de fraude.

## Diferenças em relação à abordagem da Expert

A abordagem da Expert, conforme o enunciado do desafio, propõe otimizar priorizando Recall e utilizar threshold 0,3. Nesta implementação, o `GridSearchCV` utiliza `Average Precision` e, após a busca, o threshold 0,6 é escolhido por apresentar o maior F1 entre os valores testados na validação. São escolhas metodológicas diferentes, justificadas pelos objetivos de avaliação: priorizar Recall ou buscar o maior F1 entre os thresholds avaliados.

## Como executar

O projeto informa Python **3.11.9**. Na raiz do projeto, crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

No Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

No macOS ou Linux:

```bash
source .venv/bin/activate
```

Instale as bibliotecas usadas pelo notebook:

```bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn xgboost shap jupyter
```

Abra o Jupyter e carregue `deteccao-fraude-cartao-credito.ipynb`:

```bash
jupyter notebook
```

O notebook busca o CSV pela URL indicada na seção Dataset. A execução das células realiza as análises e os treinamentos descritos. Ainda não há um arquivo `requirements.txt` no projeto.

## Estrutura do projeto

```text
.
├── .github/
├── .venv/                                  # ambiente local ignorado pelo Git; não será publicado
├── .gitignore                              # criado nesta etapa
├── README.md                               # criado nesta etapa
└── deteccao-fraude-cartao-credito.ipynb
```
