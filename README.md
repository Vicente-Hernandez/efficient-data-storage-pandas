# 📊 Efficient Data Storage with Pandas
### Training Data Ltd. — Customer Dataset Optimization

![HR Data Science](hr-image-small.png)

## 📋 Descripción

Proyecto de optimización de almacenamiento de datos para **Training Data Ltd.**, una plataforma de formación en ciencia de datos. El objetivo es transformar un dataset de clientes (`customer_train.csv`) para reducir significativamente su uso de memoria, permitiendo que los modelos predictivos se ejecuten de manera más eficiente.

El dataset contiene información anonimizada de estudiantes y si estaban buscando un nuevo empleo durante su formación. Esta información se utilizará para dirigirlos hacia posibles reclutadores.

---

## 📁 Estructura del Proyecto

```
efficient-data-storage-pandas/
│
├── notebook.ipynb          # Notebook principal con todo el análisis
├── customer_train.csv      # Dataset de clientes (subconjunto)
├── hr-image-small.png      # Imagen del proyecto
└── README.md               # Este archivo
```

---

## 🎯 Objetivos

- Convertir columnas de **dos factores** a tipo `bool`
- Convertir columnas de **enteros** a `int32`
- Convertir columnas de **flotantes** a `float16`
- Convertir columnas **categóricas nominales** a `category`
- Convertir columnas **categóricas ordinales** a categorías ordenadas
- Filtrar el dataset a estudiantes con **≥10 años de experiencia** en empresas con **≥1000 empleados**

---

## 🗂️ Descripción del Dataset

| Columna | Descripción |
|---|---|
| `student_id` | ID único para cada estudiante |
| `city` | Código de la ciudad del estudiante |
| `city_development_index` | Índice de desarrollo escalado de la ciudad |
| `gender` | Género del estudiante |
| `relevant_experience` | Indicador de experiencia laboral relevante |
| `enrolled_university` | Tipo de curso universitario matriculado |
| `education_level` | Nivel educativo del estudiante |
| `major_discipline` | Disciplina educativa del estudiante |
| `experience` | Experiencia laboral total (en años) |
| `company_size` | Número de empleados en la empresa actual |
| `company_type` | Tipo de empresa que emplea al estudiante |
| `last_new_job` | Años entre el trabajo actual y el anterior |
| `training_hours` | Horas de formación completadas |
| `job_change` | Indicador de búsqueda de nuevo empleo (1=Sí, 0=No) |

---

## 🔄 Transformaciones Aplicadas

| Columna | Tipo Original | Tipo Transformado |
|---|---|---|
| `student_id` | `int64` | `int32` |
| `city` | `object` | `category` |
| `city_development_index` | `float64` | `float16` |
| `gender` | `object` | `category` |
| `relevant_experience` | `object` | `bool` |
| `enrolled_university` | `object` | `category ordenada` |
| `education_level` | `object` | `category ordenada` |
| `major_discipline` | `object` | `category` |
| `experience` | `object` | `category ordenada` |
| `company_size` | `object` | `category ordenada` |
| `company_type` | `object` | `category` |
| `last_new_job` | `object` | `category ordenada` |
| `training_hours` | `int64` | `int32` |
| `job_change` | `float64` | `bool` |

---

## 🚀 Cómo ejecutar el proyecto

### Requisitos previos

```bash
pip install pandas jupyter
```

### Ejecutar el notebook

```bash
git clone https://github.com/Vicente-Hernandez/efficient-data-storage-pandas.git
cd efficient-data-storage-pandas
jupyter notebook notebook.ipynb
```

---

## 📉 Resultados

Tras aplicar las transformaciones, se obtiene una **reducción significativa en el uso de memoria** (superior al 60%), permitiendo que los modelos predictivos se ejecuten en tiempos mucho más razonables sin necesidad de reducir el tamaño del dataset.

---

## 🛠️ Tecnologías utilizadas

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-lightgrey?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)

---

## 👤 Autor

**Vicente Hernández**
- GitHub: [@Vicente-Hernandez](https://github.com/Vicente-Hernandez)
