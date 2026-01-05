Predicción Supervivientes Titanic (ML)

Proyecto Machine Learning: Regresión Logística con dataset Titanic Kaggle

Objetivo:
Crear modelo que prediga **probabilidad de supervivencia** de pasajeros Titanic usando:
- **Accuracy: 89.47%** | **Sensibilidad: 95.11%**
- Dataset: 891 train + 418 test registros

 Dataset Kaggle
- [Titanic Dataset](https://www.kaggle.com/c/titanic/data)
- Variables: Pclass, Sex, Age, SibSp, Parch, Fare, Embarked, Survived

Proceso end-to-end

 1. **Limpieza datos** 
- Tratados **nulos Age (20%)**, **Fare (1)**, **Embarked**
- **One-hot encoding**: Pclass, Sex, Embarked
- Eliminados Name, Ticket, Cabin, PassengerId

 2. **Análisis exploratorio (EDA)**
Mujeres 74% supervivencia vs Hombres 19%
Primera clase: 63% supervivencia vs 3ra clase: 25%
Niños <15 años: 59% supervivencia
Correlación fuerte: Sexo (-0.54), Clase (-0.32), Fare (0.26)

3. **Modelo Machine Learning**
Regresión Logística 

ROC-AUC: 0.93 | Matriz confusión: TN=233, TP=99, FN=5, FP=81

Accuracy: 89.47% | Sensibilidad: 95.11%

 4. **Visualizaciones**
- Distribución supervivencia por género/clase/edad
- **Heatmap correlaciones**
- **ROC Curve**

 Tecnologías
`Python` `Pandas` `NumPy` `Seaborn` `Matplotlib` `Scikit-learn` `Regresión Logística`

 Archivos
- 📓 **Notebook completo**: `PROYECTO_TITANIC.ipynb`
- 📊 **Dataset**: train.csv, test.csv (Kaggle)

## Resultados clave
| Métrica | Valor |
|---------|-------|
| **Accuracy** | **89.47%** |
| Sensibilidad | 95.11% |
| Especificidad | 74.19% |
| ROC-AUC | 0.93 |
