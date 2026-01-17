# Trabajo TSCD - 	Clasificación de páginas de Facebook: Un enfoque puramente relacional

## 📋 Descripción del Proyecto

Este proyecto tiene como objetivo el análisis y clasificación de nodos en redes/grafos utilizando técnicas de Machine Learning. El trabajo incluye:

- **Exploración de datos (EDA)**: Análisis exploratorio de datasets de grafos (Cora, Facebook MUSAE, Moreno Blogs)
- **Preparación de datos**: Procesamiento y transformación de datos de grafos, incluyendo generación de embeddings de nodos
- **Modelado**: Entrenamiento y evaluación de múltiples clasificadores:
  - K-Nearest Neighbors (KNN)
  - Decision Tree (DT)
  - Random Forest (RF)
  - Naive Bayes (NB)
  - Redes Neuronales (NN)

El proyecto utiliza **Neo4j** como base de datos de grafos para almacenar y consultar las relaciones entre nodos.

Los datos elaborados, las gráficas y los modelos entrenados, así como la memoria que se presentó, se pueden encontrar clicando [aquí](https://drive.google.com/drive/folders/1Q7CNw6BLGxw5aHr5Re2iqk-gdQwNMerr?usp=sharing).

---

## 📁 Estructura del Proyecto

> ⚠️ **WIP (Work In Progress)**: Actualmente solo se subirán los notebooks al repositorio. Sin embargo, para ejecutar el proyecto correctamente, es necesario crear la siguiente estructura de carpetas localmente.

```
trabajo_tscd/
│
├── README.md                    # Este archivo
├── requirements.txt             # Dependencias del proyecto
├── .env.example                 # Ejemplo de variables de entorno
├── .env                         # Variables de entorno (no subir al repo)
│
├── eda.ipynb                    # Notebook de análisis exploratorio
├── preparacion_datos.ipynb      # Notebook de preparación de datos
├── modelos.ipynb                # Notebook de entrenamiento de modelos
│
├── datos/                       # Carpeta para datasets (crear localmente)
│   ├── datos_nodos.csv          # Datos procesados de nodos
│   ├── datos_nodos_embeddings.csv
│   ├── musae_facebook_edges.csv # Dataset Facebook MUSAE
│   └── musae_facebook_target.csv
│
├── modelos/                     # Carpeta para modelos entrenados (crear localmente)
│   ├── knn_classifier.joblib
│   ├── dt_classifier.joblib
│   ├── rf_classifier.joblib
│   ├── nb_classifier.joblib
│   ├── nn_classifier.pth
│   └── *_embeddings.*           # Versiones con embeddings
│
├── resultados_eda/              # Resultados del EDA (crear localmente)
│   ├── estadisticas_train.csv
│   └── metricas.csv
│
└── resultados_modelos/          # Métricas de modelos (crear localmente)
    ├── metricas_*.csv
    └── metricas_test.csv
```

### Crear las carpetas necesarias

**Linux/macOS:**
```bash
mkdir -p datos modelos resultados_eda resultados_modelos
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path datos, modelos, resultados_eda, resultados_modelos
```

---

## 🐍 Configuración del Entorno Virtual

### En Linux/macOS

```bash
# 1. Crear el entorno virtual
python3 -m venv venv

# 2. Activar el entorno virtual
source venv/bin/activate

# 3. Instalar las dependencias
pip install -r requirements.txt

# 4. (Opcional) Verificar la instalación
pip list

# 5. Para desactivar el entorno virtual
deactivate
```

### En Windows (PowerShell)

```powershell
# 1. Crear el entorno virtual
python -m venv venv

# 2. Activar el entorno virtual
.\venv\Scripts\Activate.ps1

# 3. Instalar las dependencias
pip install -r requirements.txt

# 4. (Opcional) Verificar la instalación
pip list

# 5. Para desactivar el entorno virtual
deactivate
```

> 💡 **Nota**: Si en PowerShell aparece un error de políticas de ejecución, ejecuta primero:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

### En Windows (CMD)

```cmd
# 1. Crear el entorno virtual
python -m venv venv

# 2. Activar el entorno virtual
venv\Scripts\activate.bat

# 3. Instalar las dependencias
pip install -r requirements.txt
```

---

## 🐳 Levantar Neo4j con Docker

El proyecto utiliza Neo4j como base de datos de grafos. A continuación se muestra cómo levantar el contenedor de Docker.

### En Linux/macOS (Bash)

```bash
docker run \
    --publish=7474:7474 --publish=7687:7687 \
    --env NEO4J_AUTH=neo4j/your_password \
    neo4j:2025.12.1
```

### En Windows (PowerShell)

```powershell
docker run `
    --publish=7474:7474 --publish=7687:7687 `
    --env NEO4J_AUTH=neo4j/your_password `
    neo4j:2025.12.1
```

### Acceder a Neo4j

Una vez levantado el contenedor:

- **Interfaz web (Neo4j Browser)**: http://localhost:7474
- **Puerto Bolt (conexión desde código)**: `bolt://localhost:7687`
- **Usuario**: `neo4j`
- **Contraseña**: `your_password`

Puedes cambiar estos parámetros a placer.

---

## ⚙️ Variables de Entorno

Copia el archivo `.env.example` a `.env` y configura las variables necesarias:
---
