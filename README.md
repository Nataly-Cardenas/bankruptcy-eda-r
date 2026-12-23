# Predicción de bancarrota empresarial · EDA en R

**Español** · [English](README.en.md)

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-r/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-eda-r.svg" width="100%" alt="Señales de quiebra: análisis exploratorio en R"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-r/"><img src="https://img.shields.io/badge/Leer%20el%20libro-0601AB?style=for-the-badge" alt="Leer el libro"/></a>
  <a href="https://dashboardvisualitation.vercel.app"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/Datos%20UCI-776EFE?style=for-the-badge" alt="Datos UCI"/></a>
  <img src="https://img.shields.io/badge/R%20%C2%B7%20Bookdown-0601AB?style=for-the-badge" alt="R y Bookdown"/>
</p>

Libro digital en **R con Bookdown** que busca qué distingue a las empresas que quiebran a partir de sus estados financieros. Usa el dataset *Taiwanese Bankruptcy Prediction*: 6.819 empresas de la Bolsa de Taiwán (1999–2009) y 95 ratios financieros.

> [!NOTE]
> Es la edición en R del [EDA en Python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python). Sigue la misma organización, pero cada lenguaje hace su propia división de los datos, así que las cifras varían un poco.

## Hallazgos principales

El análisis usa solo las 5.456 empresas de entrenamiento.

- **La quiebra es poco frecuente:** 187 empresas, el 3,43 %.
- **84 de los 93 ratios numéricos difieren** entre empresas quebradas y solventes (Mann-Whitney U con corrección de Holm).
- **Más rentabilidad, menos quiebra; más deuda, más quiebra.** Es la misma conclusión que en Python.
- **Ningún ratio basta por sí solo:** la correlación más alta es moderada (|ρ| = 0,244).
- **Hay mucha redundancia:** 55 pares de ratios tienen una correlación de 0,80 o más.

| Ratio | ρ de Spearman con la quiebra |
|---|:---:|
| *Persistent EPS in the Last Four Seasons* | −0,244 |
| *Net Income to Total Assets* | −0,240 |
| *Total debt/Total net worth* | +0,231 |
| *Debt ratio %* | +0,228 |
| *Borrowing dependency* | +0,228 |

Son asociaciones, no causas.

## Archivos

| Archivo | Qué contiene |
|---|---|
| `portada.Rmd` | Presentación, objetivos y marco teórico |
| `EDA_completo.Rmd` | El análisis completo en R |
| `_bookdown.yml`, `_output.yml`, `custom.css`, `book-ui.html` | Configuración, estilos y navegación del libro |
| `data/` | Datos originales y división de entrenamiento y prueba |
| `docs/` | Libro compilado que publica GitHub Pages |

Los capítulos numerados (`01-…` a `07-…`), `index.Rmd` y `EDA_completo_copy.Rmd` son versiones anteriores y no forman parte del libro.

## Cómo construir el libro

Requiere R y [Pandoc](https://pandoc.org/installing.html) (RStudio ya lo incluye).

```r
install.packages(c("bookdown", "tidyverse", "e1071", "scales", "knitr",
                   "kableExtra", "patchwork", "car", "base64enc"))

bookdown::render_book("portada.Rmd", "bookdown::gitbook")
```

El resultado queda en `docs/index.html` y `docs/EDA.html`.

<details>
<summary><b>Notas técnicas</b></summary>

- **Windows:** R debe usar una configuración regional UTF-8 para interpretar los identificadores con tildes. Si hace falta, ejecuta antes `Sys.setlocale("LC_CTYPE", "English_United States.utf8")`.
- **Gráficas:** se exportan a SVG para que se vean nítidas al ampliar. Las galerías se guardan en `docs/figures/` y se cargan bajo demanda.
- **Boxplots:** conservan el rango completo y muestran los valores atípicos en rojo.
- **Navegación:** `book-ui.html` añade el índice de la página a la derecha.

</details>

## El proyecto completo

| Etapa | Repositorio |
|---|---|
| EDA en Python | [bankruptcy-eda-python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python) |
| **EDA en R** | este repositorio |
| Modelado | [bankruptcy-prediction-ml](https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml) |
| Dashboard | [DASH_VIZ](https://github.com/lauraformore/DASH_VIZ) |

## Autoras

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Departamento de Matemáticas, Física y Ciencia de Datos, Universidad del Norte. Asignatura: Visualización de Datos. Publicado originalmente en [lauraformore/BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R).
