# Predicción de bancarrota empresarial · EDA en R

<details>
<summary><b>🇬🇧 Read in English</b></summary>
<br>

**Corporate Bankruptcy Prediction · EDA in R**


<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-r/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-eda-r-en.svg" width="100%" alt="Warning signs of bankruptcy: exploratory analysis in R"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-r/"><img src="https://img.shields.io/badge/Read%20the%20book-0601AB?style=for-the-badge" alt="Read the book"/></a>
  <a href="https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/UCI%20data-776EFE?style=for-the-badge" alt="UCI data"/></a>
  <img src="https://img.shields.io/badge/R%20%C2%B7%20Bookdown-0601AB?style=for-the-badge" alt="R and Bookdown"/>
</p>

Digital book written in **R with Bookdown** on what sets bankrupt companies apart, based on their financial statements. It uses the *Taiwanese Bankruptcy Prediction* dataset: 6,819 companies listed on the Taiwan Stock Exchange (1999–2009) and 95 financial ratios.

*The book is in Spanish.*

> **Note:** This is the R edition of the [EDA in Python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python). It follows the same structure, but each language makes its own data split, so the figures vary slightly.

## Main findings

The analysis uses only the 5,456 training companies.

- **Bankruptcy is rare:** 187 companies, 3.43%.
- **84 of the 93 numeric ratios differ** between bankrupt and solvent companies (Mann-Whitney U with Holm correction).
- **More profitability, less bankruptcy; more debt, more bankruptcy.** The same conclusion as in Python.
- **No single ratio is enough:** the highest correlation is moderate (|ρ| = 0.244).
- **There is a lot of redundancy:** 55 pairs of ratios have a correlation of 0.80 or higher.

| Ratio | Spearman ρ with bankruptcy |
|---|:---:|
| *Persistent EPS in the Last Four Seasons* | −0.244 |
| *Net Income to Total Assets* | −0.240 |
| *Total debt/Total net worth* | +0.231 |
| *Debt ratio %* | +0.228 |
| *Borrowing dependency* | +0.228 |

These are associations, not causes.

## Files

| File | What it contains |
|---|---|
| `portada.Rmd` | Introduction, objectives and theoretical framework |
| `EDA_completo.Rmd` | The full analysis in R |
| `_bookdown.yml`, `_output.yml`, `custom.css`, `book-ui.html` | Book configuration, styles and navigation |
| `data/` | Original data and train/test split |
| `docs/` | Compiled book published by GitHub Pages |

The numbered chapters (`01-…` to `07-…`), `index.Rmd` and `EDA_completo_copy.Rmd` are earlier versions and are not part of the book.

## Building the book

R and [Pandoc](https://pandoc.org/installing.html) are required (RStudio already includes Pandoc).

```r
install.packages(c("bookdown", "tidyverse", "e1071", "scales", "knitr",
                   "kableExtra", "patchwork", "car", "base64enc"))

bookdown::render_book("portada.Rmd", "bookdown::gitbook")
```

The output is written to `docs/index.html` and `docs/EDA.html`.

<details>
<summary><b>Technical notes</b></summary>

- **Windows:** R must use a UTF-8 locale to read identifiers with accents. If needed, first run `Sys.setlocale("LC_CTYPE", "English_United States.utf8")`.
- **Charts:** exported to SVG so they stay sharp when zoomed. Galleries are stored in `docs/figures/` and loaded on demand.
- **Boxplots:** they keep the full range and show outliers in red.
- **Navigation:** `book-ui.html` adds the page index on the right.

</details>

## The full project

| Stage | Repository |
|---|---|
| EDA in Python | [bankruptcy-eda-python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python) |
| **EDA in R** | this repository |
| Modeling | [bankruptcy-prediction-ml](https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml) |
| Dashboard | [bankruptcy-dashboard-dash](https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash) |

## Authors

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Department of Mathematics, Physics and Data Science, Universidad del Norte. Course: Data Visualization. Originally published at [lauraformore/BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R).

</details>

<details open>
<summary><b>🇪🇸 Español</b></summary>
<br>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-r/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-eda-r.svg" width="100%" alt="Señales de quiebra: análisis exploratorio en R"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-eda-r/"><img src="https://img.shields.io/badge/Leer%20el%20libro-0601AB?style=for-the-badge" alt="Leer el libro"/></a>
  <a href="https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/Datos%20UCI-776EFE?style=for-the-badge" alt="Datos UCI"/></a>
  <img src="https://img.shields.io/badge/R%20%C2%B7%20Bookdown-0601AB?style=for-the-badge" alt="R y Bookdown"/>
</p>

Libro digital en **R con Bookdown** que busca qué distingue a las empresas que quiebran a partir de sus estados financieros. Usa el dataset *Taiwanese Bankruptcy Prediction*: 6.819 empresas de la Bolsa de Taiwán (1999–2009) y 95 ratios financieros.

> **Nota:** Es la edición en R del [EDA en Python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python). Sigue la misma organización, pero cada lenguaje hace su propia división de los datos, así que las cifras varían un poco.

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
| Dashboard | [bankruptcy-dashboard-dash](https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash) |

## Autoras

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Departamento de Matemáticas, Física y Ciencia de Datos, Universidad del Norte. Asignatura: Visualización de Datos. Publicado originalmente en [lauraformore/BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R).

</details>
