<div align="center">

# 🫀 Predicción de enfermedad cardiovascular

### Machine Learning para clasificar la presencia de enfermedad cardiovascular a partir de un examen médico y de hábitos de vida

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![ROC-AUC](https://img.shields.io/badge/ROC--AUC-0.80-2ea44f)
![Proyecto](https://img.shields.io/badge/Proyecto-acad%C3%A9mico%20y%20portafolio-blue)

</div>

---

Proyecto de Machine Learning para clasificar si una persona presenta enfermedad cardiovascular a partir de mediciones de un examen médico y de sus hábitos. Incluye limpieza justificada de datos, comparación de tres modelos con validación cruzada y una interpretación honesta de lo que el modelo aprendió y de sus límites.

> [!WARNING]
> **Aviso:** es un proyecto académico y de portafolio. No es una herramienta de diagnóstico ni reemplaza una valoración médica.

## 🎯 Resultado en una línea

> Con validación cruzada de 5 particiones, los modelos alcanzan un **ROC-AUC cercano a 0,80** (contra 0,50 de un modelo que adivina). La **presión arterial sistólica** es, con diferencia, la variable más influyente.

## 🧭 Objetivo

Construir y evaluar modelos de clasificación binaria que estimen la presencia de enfermedad cardiovascular (`cardio`: 1 = sí, 0 = no) y entender qué variables pesan más en la predicción.

## 📊 Datos

- **Fuente:** dataset *Cardiovascular Disease* de Kaggle (`cardio_train.csv`). <!-- Pega aquí el enlace exacto de Kaggle -->
- **Tamaño original:** 70.000 registros y 13 columnas.
- **Clases balanceadas:** 50 % / 50 %.
- Los datos no se incluyen en este repositorio: descárgalos de Kaggle y colócalos en la carpeta `data/` (revisa la licencia del dataset antes de redistribuirlo).

### Variables

| Variable | Descripción |
|---|---|
| `age` | Edad en días (convertida a años en el análisis) |
| `gender` | Género, codificado 1 / 2 (el dataset no documenta qué número es cada uno) |
| `height`, `weight` | Estatura (cm) y peso (kg) |
| `ap_hi`, `ap_lo` | Presión arterial sistólica y diastólica (mmHg) |
| `cholesterol` | Categoría: 1 = normal, 2 = por encima de lo normal, 3 = muy por encima |
| `gluc` | Glucosa, con las mismas tres categorías |
| `smoke`, `alco`, `active` | Fuma, consume alcohol y realiza actividad física (0 / 1, autorreportados) |
| `cardio` | **Variable objetivo:** presencia de enfermedad cardiovascular |

## 🧹 Limpieza de datos

| Paso | Criterio | Filas |
|---|---|---|
| Duplicados | Filas idénticas sin contar `id` | 24 eliminadas |
| Valores imposibles | Sistólica fuera de 70–250 o diastólica fuera de 40–160 mmHg, diastólica mayor que sistólica, estatura fuera de 120–220 cm, peso fuera de 35–200 kg | 1.400 eliminadas (2 %) |
| **Resultado** | | **68.576 filas** |

Los datos originales traían errores de captura evidentes (presión sistólica de hasta 16.020 mmHg, valores negativos, personas de 55 cm o 10 kg).

> **Decisión sobre valores extremos:** solo se eliminaron valores físicamente imposibles. Los extremos posibles (por ejemplo, presión de 180/110 o más) se conservaron porque son clínicamente relevantes: en este dataset, 86 % de esos casos tiene enfermedad. Un recorte automático por rango intercuartílico (1,5 × IQR) los elimina todos, descarta cerca de 6.000 filas y empeora ligeramente el resultado (ver análisis de sensibilidad).

## 🛠️ Metodología

- **Variables creadas:** edad en años, índice de masa corporal (IMC) y presión de pulso (sistólica − diastólica).
- **Modelos comparados:** regresión logística, Random Forest y Gradient Boosting. <!-- Ajusta esta lista a los modelos que realmente usaste -->
- **Evaluación:** validación cruzada estratificada de 5 particiones, con las transformaciones dentro de un `Pipeline` para evitar fuga de información.
- **Métricas:** ROC-AUC, exactitud, recall y precisión, frente a un modelo base que predice la clase mayoritaria.

## 📈 Resultados

<!-- Reemplaza estos valores con los de tu notebook si difieren -->

| Modelo | ROC-AUC | Exactitud | Recall | Precisión |
|---|:---:|:---:|:---:|:---:|
| Modelo base (clase mayoritaria) | 0,500 | 0,505 | 0,00 | 0,00 |
| Regresión logística | 0,791 | 0,728 | 0,667 | 0,754 |
| Random Forest | 0,800 | 0,735 | 0,689 | 0,754 |
| **Gradient Boosting** | **0,801** | 0,735 | 0,691 | 0,753 |

El rendimiento se estanca cerca de 0,80 aunque se use un modelo más complejo, lo que sugiere un techo impuesto por las variables disponibles.

## 🔍 Hallazgos

- **La presión sistólica domina el modelo.** La tasa de enfermedad pasa de 23 % con sistólica menor de 120 mmHg a cerca de 84 % con 140 o más.
- **Edad y colesterol aportan de forma moderada** (en colesterol: 44 %, 60 % y 76 % de enfermedad en las categorías 1, 2 y 3).
- **IMC, glucosa y actividad física aportan poco** una vez se conocen las demás variables.
- **Tabaco y alcohol salen con signo contrario al esperado** (menos enfermedad entre quienes lo reportan). No indica que protejan: probablemente refleja sesgos del autorreporte y confusión con otras variables.

## 🧪 Análisis de sensibilidad

| Tratamiento de valores extremos | Filas | ROC-AUC (regresión logística) | ROC-AUC (Gradient Boosting) |
|---|---:|:---:|:---:|
| Sin limpiar | 69.976 | 0,784 | 0,803 |
| **Eliminar solo lo imposible (elegido)** | 68.576 | 0,791 | 0,801 |
| Además, recorte por IQR | 62.478 | 0,787 | 0,796 |

Crear el IMC y la presión de pulso no mejoró el ROC-AUC (0,79 y 0,80 con o sin ellas); se conservaron por su interpretabilidad. Como las filas difieren entre escenarios, las diferencias pequeñas no deben leerse como definitivas.

## ⚠️ Limitaciones

- Es un conjunto de exámenes con posibles errores de captura; no es un estudio clínico controlado.
- Colesterol y glucosa vienen en tres categorías, sin los valores numéricos.
- Tabaco, alcohol y actividad física son autorreportados.
- No se especifica qué diagnóstico cardiovascular representa `cardio` ni cómo se determinó.
- El ROC-AUC de 0,80 describe validación cruzada interna; no hay validación en datos externos.

## 🚀 Posibles mejoras

- Ajuste de hiperparámetros y calibración de probabilidades.
- Interpretabilidad con SHAP.
- Validar el modelo con otro conjunto de datos.

---

## 👤 Autor

**Juan Fernando Linares Díaz** · Estudiante de Ingeniería de Sistemas · Ciencia de Datos

[GitHub](https://github.com/JuanFe-23) · LinkedIn <!-- Pega aquí tu enlace de LinkedIn -->
