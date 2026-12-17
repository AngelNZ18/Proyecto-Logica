# Recetario Inteligente | Recomendador de Recetas Mexicanas

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square)

## Descripción

Sistema de recomendación de recetas mexicanas desarrollado como proyecto académico de Lógica de la Universidad Iberoamericana Ciudad de México (IBERO), dentro del programa de Ingeniería en Inteligencia Artificial.

El proyecto busca reducir el desperdicio de alimentos mediante recomendaciones basadas en el inventario disponible y la vida útil estimada de los ingredientes. Integra un núcleo de análisis en Python con una aplicación web interactiva que consume datos exportados en formato JSON.

## Prototipo

**[Consultar Recetario Inteligente](https://recetario-ibero.netlify.app/)**

La interfaz permite explorar recetas, administrar un inventario doméstico y planificar menús de varios días.

## Funcionalidades

- Administración del inventario: productos, cantidades, fechas de compra y caducidad estimada.
- Recomendación de recetas según los ingredientes disponibles, faltantes y próximos a caducar.
- Consulta y filtrado del recetario por categoría, ingredientes, duración, dificultad y disponibilidad.
- Planeación de menús de varios días a partir de recetas relacionadas por sus ingredientes.
- Clasificación automática de recetas mediante un árbol de decisión.
- Persistencia local del inventario y descarga de datos en formato JSON.

## Tecnologías

| Tecnología | Aplicación |
| --- | --- |
| Python y Jupyter Notebook | Preparación de datos y desarrollo del núcleo analítico. |
| pandas y NumPy | Limpieza, transformación y análisis de datos. |
| NetworkX | Representación y validación de grafos. |
| scikit-learn | Entrenamiento y evaluación del modelo de clasificación. |
| Matplotlib | Visualización de resultados. |
| HTML5, CSS3 y Bootstrap | Estructura y presentación de la interfaz. |
| JavaScript y jQuery | Interactividad y ejecución de la lógica en el navegador. |
| JSON y localStorage | Intercambio de datos y almacenamiento local. |
| Netlify | Alojamiento del prototipo web estático. |
| LaTeX | Documentación técnica del proyecto. |

## Fundamentos y resultados

El sistema combina lógica proposicional para evaluar la disponibilidad de ingredientes, grafos bipartitos para modelar sus relaciones con las recetas, distancia de Jaccard para comparar platillos y los algoritmos de Kruskal y Dijkstra para agrupar y encadenar recetas. El árbol de decisión completa la clasificación gastronómica.

Según la documentación del equipo, el recetario final contiene **528 recetas** y **51 ingredientes canónicos**. El modelo obtuvo una exactitud de **68.4 %** y un F1-macro de **0.566** en el conjunto de prueba. Estos resultados corresponden a la evaluación académica documentada.

## Datasets utilizados

| Archivo | Fuente |
| --- | --- |
| `recetasdelaabuela.csv` | [RecetasDeLaAbuela — SomosNLP / Hugging Face](https://huggingface.co/datasets/somosnlp/RecetasDeLaAbuela) |
| `foodkeeper_vida_util_dias.csv` | [FSIS FoodKeeper Data — USDA](https://catalog.data.gov/dataset/fsis-foodkeeper-data) |

## Estructura del proyecto

```text
Proyecto-Logica/
├── Proyecto/                              # Núcleo del proyecto
├── Web/
│   └── Recetario/                         # Aplicación web
├── documentacion_proyecto_final_logica_tex.tex
├── LICENSE
└── README.md
```

## Ejecución local

### Aplicación web

Clona o descarga el repositorio y ejecuta un servidor HTTP local desde la carpeta de la aplicación:

```bash
git clone https://github.com/AngelNZ18/Proyecto-Logica.git
cd Proyecto-Logica/Web/Recetario
python -m http.server 8000
```

Abre `http://localhost:8000` en el navegador. También puedes utilizar Live Server de Visual Studio Code. La interfaz requiere los seis archivos JSON de `exports/`; deben estar disponibles para el navegador. No es recomendable abrir `index.html` directamente mediante doble clic.

### Núcleo analítico

Para trabajar con el notebook `proyectoLogica.ipynb` descrito en la documentación, utiliza un entorno de Python con Jupyter y las librerías principales:

```bash
python -m pip install jupyter pandas numpy networkx matplotlib scikit-learn
```

Abre el notebook y revisa las rutas de los datasets antes de ejecutar sus celdas en orden. El entrenamiento y la exportación de datos corresponden a la etapa analítica; el prototipo estático no necesita un servidor Python de inferencia.

## Documentación

La metodología, formulación matemática, algoritmos, evaluación y proceso de desarrollo se encuentran en la [documentación técnica original](documentacion_proyecto_final_logica_tex.tex).

## Contexto académico

Proyecto final de Lógica, desarrollado con fines educativos en la Universidad Iberoamericana Ciudad de México. La aplicación constituye un prototipo académico y las estimaciones de vida útil son orientativas; no garantizan la seguridad de los alimentos.

### Autores del proyecto

- Ruelas Cuevas Bernardo
- Nuñez Zamudio Angel
- Toriz Alva Nayib Alexis

Este repositorio es un fork de [Mangel1800/Proyecto-Logica](https://github.com/Mangel1800/Proyecto-Logica) y se conserva como parte del portafolio académico de uno de sus integrantes.

## Licencia

El código se distribuye bajo la GNU General Public License v3.0 (GPL-3.0). Consulta el archivo [LICENSE](LICENSE) para conocer sus términos y condiciones.

Los datasets, recursos y dependencias de terceros se rigen por sus respectivas licencias y condiciones de uso.

---

Universidad Iberoamericana · Ingeniería en Inteligencia Artificial · Proyecto académico de Lógica
