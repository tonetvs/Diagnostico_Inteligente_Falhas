# Diagnóstico Inteligente de Falhas em Máquinas com Ensemble Preditivo

Este projeto tem como objetivo detectar falhas em máquinas industriais e, quando identificadas, classificar o tipo específico da falha. A abordagem utiliza aprendizado de máquina supervisionado, técnicas de balanceamento, stacking e avaliações robustas com ênfase em aplicação real para manutenção preditiva. O foco é criar uma solução precisa, interpretável e com potencial direto de aplicação industrial.

## Objetivo

1. **Detectar automaticamente se uma máquina vai falhar nos próximos ciclos** (classificação binária).
2. **Classificar o tipo da falha** entre quatro categorias predefinidas, caso a falha seja detectada (classificação multiclasse).

---

## 1. Pipeline de Modelagem

```mermaid
flowchart TD
  A[Carregamento da base de dados] --> B[Analise exploratoria]
  B --> C[Balanceamento SMOTE e Padronizacao]
  C --> D[Modelo 1 - Deteccao de Falhas com Stacking]
  D -->|Se falha detectada| E[Modelo 2 - Classificacao do Tipo de Falha]
  E --> F[Avaliacao final e interpretacao]
```

### Detalhes do Modelo 1 (Falha ou Não)

- **Modelos base**: Random Forest + XGBoost
- **Meta-modelo**: Regressão Logística
- **Validação**: Cross-Validation (CV=5)
- **Threshold ajustado**: 0.93 (val) e 0.79 (teste)
- **Balanceamento**: SMOTE apenas no conjunto de treino
- **Scaler**: StandardScaler apenas no treino

### Detalhes do Modelo 2 (Tipo de Falha)

- **Algoritmo base**: Random Forest Classifier
- **Classes**:
  - Heat Dissipation Failure
  - Overstrain Failure
  - Power Failure
  - Tool Wear Failure
- **Classificação feita apenas nos exemplos com falha detectada**

---

## 2. Métricas de Desempenho

### Detecção de Falhas (Modelo 1)

#### Validação:

- **Accuracy**: 98%
- **Precision**: 82.9%
- **Recall**: 68.0%
- **F1 Score**: 74.7%
- **ROC AUC**: 0.991

#### Teste:

- **Accuracy**: 98%
- **Precision**: 68.4%
- **Recall**: 79.6%
- **F1 Score**: 73.6%
- **ROC AUC**: 0.957

> O modelo demonstrou robustez e generalização, mesmo com dados desbalanceados. Ótimo desempenho em detectar falhas com poucas ocorrências, mantendo baixo número de falsos positivos.

### Classificação do Tipo de Falha (Modelo 2)

#### Validação:

- **Accuracy**: 91.8%
- **F1 Score (macro)**: 92.8%
- **Precision (macro)**: 94.0%
- **Recall (macro)**: 92.5%
- **ROC AUC (macro)**: 0.988

#### Teste:

- **Accuracy**: 84%
- **F1 Score (macro)**: 81.8%
- **Precision (macro)**: 82.9%
- **Recall (macro)**: 81.3%
- **ROC AUC (macro)**: 0.975

> O modelo apresentou ótimo desempenho mesmo com poucas amostras por classe. Todas as classes atingiram F1 acima de 0.70, com destaque para "Heat Dissipation" e "Power Failure".

---

## 3. Visualizações e Análises

- Matriz de confusão binária (falha ou não)
- Matriz de confusão multiclasse (tipo de falha)
- Análise individual de desempenho por classe
- Ajuste fino de threshold para maximizar recall com controle de falsos positivos

---

## 4. Conclusão

O pipeline proposto mostrou-se extremamente eficaz na detecção de falhas e na posterior classificação do tipo de falha, com forte capacidade de generalização mesmo com classes desbalanceadas. As métricas atingidas demonstram que o modelo é aplicável em cenários industriais reais e pode ser integrado a sistemas de monitoramento e decisão para manutenção preditiva.

---

## Requisitos

As bibliotecas utilizadas estão listadas em `requirements.txt`, incluindo:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
- imbalanced-learn

---

## Execução

O notebook `Diagnóstico_inteligente_de_falhas_maquinas.ipynb` contém todas as análises, modelagens e visualizações.
Pode ser aberto diretamente em Jupyter ou Google Colab.

---

## Autor

**Heitor Tonet**\
Engenheiro de Controle e Automação e Cientista de Dados, com foco em manutenção preditiva industrial, especializado em modelos de RUL, detecção de falhas, séries temporais e simulações baseadas em física.

---

## Licença

MIT License

