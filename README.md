# Estadística Computacional: Jackknife, Bootstrap y Algoritmo EM en R

![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![RMarkdown](https://img.shields.io/badge/RMarkdown-LaTeX%20%2B%20TikZ-75AADB?style=flat)
![Métodos Computacionales](https://img.shields.io/badge/M%C3%A9todos-Jackknife%20%7C%20Bootstrap%20%7C%20EM-AD1457?style=flat)

Desarrollo teórico-práctico e implementación reproducible en **R** de tres pilares fundamentales de la inferencia computacional moderna: **Jackknife**, **Bootstrap** (no paramétrico y paramétrico) y el **Algoritmo Expectación–Maximización (EM)**.

---

## Contenidos principales

1. **Jackknife (*Leave-One-Out*):**
   - Formulación de estimadores $\hat{\theta}_{(i)}$, aproximación y corrección de sesgo ($b_{\text{jack}}$), pseudo-valores y análisis de propiedades/limitaciones.
   - Aplicaciones prácticas en evaluación de sesgo en proporciones y estimadores no lineales.
2. **Bootstrap (Efron):**
   - **Bootstrap no paramétrico y paramétrico** ($B = 2000$ réplicas): estimación de error estándar sin supuestos de normalidad e intervalos de confianza percentil al 95%.
   - Experimentos de simulación reproducibles (por ejemplo, estimación de proporciones e inferencia de media poblacional en distribuciones asimétricas como $\text{Beta}(2, 5)$).
3. **Algoritmo EM (Expectación–Maximización):**
   - Planteamiento general para datos incompletos / variables latentes (paso E y paso M), propiedades de monotonicidad de la log-verosimilitud y conexiones con inferencia estadística computacional.
4. **Diagramas y documentación reproducible:** Esquemas visuales construidos en LaTeX/TikZ y simulaciones integradas con semillas fijas en un único archivo `.Rmd`.

---

## Estructura del repositorio

```text
estadistica-computacional-resampling-em/
├── Informe_Estadistica_Computacional.Rmd # Teoría, diagramas TikZ y simulaciones en R
├── Informe_Estadistica_Computacional.pdf # Informe final compilado (32 páginas)
└── Escudo_IESpng.png                     # Recurso gráfico para portada LaTeX
```

---

## Cómo reproducir

Requisitos: **R**, **RMarkdown** y **LaTeX (XeLaTeX)** con soporte TikZ.

```r
# Compilar el informe reproducible desde la raíz del repositorio
rmarkdown::render("Informe_Estadistica_Computacional.Rmd")
```

---

## Autoría

- **Osvaldo González**, **Jorge Correa**, **Martín Reyes** y **Víctor Ulloa**
- **Asignatura:** Estadística Computacional (IES-322) · Ingeniería en Estadística, Universidad Católica del Maule (UCM).
- **Docente:** Rodrigo Barrera Guajardo.
