# Análisis de Churn de Clientes de Telecomunicaciones
## 📌 Descripción del Proyecto
Este proyecto se centra en el análisis de la tasa de cancelación de clientes (churn) para una empresa de telecomunicaciones, 
TelecomX LATAM. El objetivo principal es identificar los factores clave que influyen en la decisión de un cliente de cancelar 
su servicio y desarrollar un modelo predictivo para predecir qué clientes tienen una alta probabilidad de irse. Esto permitirá 
a la empresa implementar estrategias de retención proactivas y dirigidas.

##   🛠️ Tecnologías y Librerías Utilizadas
El proyecto utiliza una variedad de librerías de Python para la manipulación de datos, el análisis exploratorio y el modelado de aprendizaje automático. Las principales librerías incluyen:

- pandas y numpy: Para la gestión y manipulación de los datos.

- scikit-learn: Para el preprocesamiento de datos (como StandardScaler y OneHotEncoder), la creación de pipelines (Pipeline, ColumnTransformer), la selección de modelos (train_test_split, GridSearchCV) y la evaluación de su rendimiento (classification_report, confusion_matrix, accuracy_score, precision_score, recall_score, f1_score).

- imblearn: Para manejar el desequilibrio de clases en los datos mediante la técnica de sobremuestreo SMOTE (imblearn.over_sampling.SMOTE).

- matplotlib y seaborn: Para la visualización de datos y la creación de gráficos.

- Modelos de aprendizaje automático: Se utilizan modelos como la Regresión Logística y el Random Forest Classifier para la predicción de churn.

## 📊 Metodología del Análisis
El proyecto sigue una metodología clara, que incluye:

- Extracción de Datos: Los datos se cargan directamente desde un archivo CSV alojado en un repositorio de GitHub.

- Preprocesamiento de Datos: Se realizan transformaciones esenciales, como la eliminación de columnas irrelevantes (por ejemplo, customerID). Además, se aplica la codificación OneHotEncoder para convertir las variables categóricas en un formato numérico adecuado para los modelos.

- Modelado Predictivo: Se entrena un modelo para predecir la probabilidad de que un cliente abandone el servicio, utilizando un pipeline que integra el preprocesamiento de los datos con el modelo de clasificación.

## 📈 Hallazgos y Conclusiones
Los resultados del análisis sugieren que los factores más influyentes en la cancelación de clientes son:

- El tipo de contrato del cliente (account.Contract).

- El método de pago (account.PaymentMethod).

- El servicio de internet (internet.InternetService).

- La antigüedad del cliente (customer.tenure).

- Los cargos mensuales y totales (account.Charges.Monthly y account.Charges.Total).

El informe también destaca que los clientes con un contrato mes a mes, aquellos que usan cheque electrónico como método de pago y los que tienen servicio de fibra óptica, son más propensos a cancelar.

## 🚀 Recomendaciones Estratégicas
El proyecto concluye con varias recomendaciones estratégicas para mitigar el churn, incluyendo:

- Ofrecer incentivos para que los clientes opten por contratos más largos, como contratos de uno o dos años, para aumentar la lealtad.

- Mejorar la experiencia de los clientes con contratos a corto plazo.

- Incentivar el cambio de método de pago de cheque electrónico a opciones automáticas, ofreciendo recompensas o simplificando el proceso.

- Analizar la estructura de precios y ofrecer opciones más flexibles para los clientes, ajustándose a sus presupuestos y necesidades.
