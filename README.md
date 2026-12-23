# projeto_deteccao_fraude_cartao_credito

# Detecção de Fraude em Cartão de Crédito

Notebook desenvolvido no Google Colab para classificar transações em **normal (0)** ou **fraude (1)** a partir de `Time`, `Amount`, variáveis anonimizadas `V1`–`V28` e `Class`.

## Por que o desbalanceamento muda a avaliação
Com cerca de 99,8% de transações normais e ~0,17% de fraudes, um modelo trivial que prevê `0` para tudo alcança acurácia altíssima e recall zero. Por isso, o foco da avaliação está em **recall**, **precisão** e **F1-score** da classe `1`, além da curva Precisão-Recall.

## Preparação dos dados
- Criação de `Amount_log = np.log1p(Amount)` para reduzir assimetria de valores.
- Padronização com `StandardScaler` dentro de `Pipeline` (evitando vazamento de dados).
- Divisão treino/teste estratificada (`stratify=y`).

## Comparação de modelos (classe fraude)

| modelo  | 	recall_fraude | 	precision_fraude |	f1_fraude |	roc_auc |	pr_auc
| :--- | :---: | :---: | :---: | :---: | :---: |
| XGBoost |	0.836735 |	0.625954 |	0.716157 |	0.986194 |	0.853419
| RandomForest_balanced |	0.755102 |	0.961039 |	0.845714 |	0.957566 |	0.855476
| LogReg_baseline |	0.653061 |	0.831169 |	0.731429 |	0.959493 |	0.738603



