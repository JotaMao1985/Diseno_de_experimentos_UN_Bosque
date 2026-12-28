# Diseño de Experimentos (20920) · Universidad El Bosque · 2026-II

Material de estudio del curso: 10 capítulos interactivos, con el código en R y en Python,
y 4 anexos complementarios. Se lee en el sitio: <https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/>.

Texto guía: Montgomery, *Design and Analysis of Experiments*, 9.ª ed. La columna «Montgomery» da
las secciones del libro que sigue cada documento. Los paquetes son los que cargan sus bloques de código,
sin los que ya trae cada lenguaje.

## Capítulos

| Capítulo | Semanas | Montgomery | Paquetes de R | Paquetes de Python |
|---|---|---|---|---|
| [1. Introducción al diseño de experimentos y experimentos comparativos simples](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-1-introduccion-comparativos.html) | 1 | 1.1–1.6, 2.1 y 2.4–2.6 | R base | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [2. Diseño completamente al azar y análisis de varianza](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-2-dca-anova.html) | 2–3 | 3.1–3.3 y 3.6–3.8 | `agricolae` | `numpy`, `pandas`, `patsy`, `scipy`, `statsmodels` |
| [3. Comparaciones múltiples y contrastes](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-3-comparaciones-multiples.html) | 4 | 3.5 | `agricolae`, `emmeans`, `multcomp` | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [4. Verificación de supuestos y alternativas no paramétricas](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-4-supuestos-no-parametrica.html) | 5 | 3.4, 3.11 y 15.1 | `car` | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [5. Diseños en bloques completos al azar](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-5-bloques-completos.html) | 6–7 | 4.1 | `agricolae`, `nlme` | `numpy`, `pandas`, `scikit-learn`, `scipy`, `statsmodels` |
| [6. Cuadros latinos y cuadrados grecolatinos](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-6-cuadros-latinos.html) | 8–10 | 4.2 y 4.3 | `agricolae` | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [7. Diseños factoriales](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-7-factoriales.html) | 11 | 5.1 a 5.6 | `DoE.base` | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [8. Diseños 2^k y superficie de respuesta](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-8-dos-k-superficie.html) | 12 | 6.1 a 6.9, 8.2 y 11.1 a 11.4 | `FrF2`, `rsm` | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [9. Diseños anidados](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-9-anidados.html) | 13 | 14.1 a 14.3, 13.4, 13.5 y 13.6.1 | `nlme` | `numpy`, `pandas`, `scipy`, `statsmodels` |
| [10. Parcelas divididas y medidas repetidas](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/capitulo-10-parcelas-divididas.html) | 14 y 15 | 14.4, 14.5 y 15.4 | `agricolae`, `nlme` | `numpy`, `pandas`, `scipy`, `statsmodels` |

## Anexos

Fuera del cronograma y no evaluables.

| Anexo | Papel | Montgomery | Paquetes de R | Paquetes de Python |
|---|---|---|---|---|
| [A0. Fundamentos estadísticos y distribuciones de muestreo](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/anexo-0-fundamentos-estadisticos.html) | Repaso previo | 2.2–2.3 | R base | `numpy`, `scipy` |
| [A1. Diseños en bloques incompletos balanceados](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/anexo-1-bloques-incompletos.html) | Material complementario | 4.4 | `agricolae` | `numpy`, `pandas`, `scipy` |
| [A2. Cuadrados de Youden](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/anexo-2-cuadrados-youden.html) | Material complementario | S4.3 | R base | `numpy`, `pandas`, `scipy` |
| [A3. Modelos de efectos aleatorios](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/anexo-3-efectos-aleatorios.html) | Material complementario | 3.9 y 13 | `nlme` | `numpy`, `pandas`, `scipy`, `statsmodels` |

## Talleres y proyecto aplicado

- [Taller 1 · Corte I · Peritaje de análisis (con dictámenes)](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/taller-1-corte-i.html)
- [Taller 2 · Corte II · Peritaje de diseños (con dictámenes)](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/taller-2-corte-ii.html)
- [Proyecto aplicado · Corte III · Diseñar, correr y defender un experimento](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/proyecto-aplicado-corte-iii.html)

## Diapositivas de clase

- Capítulo 5: [sesión 1](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-5-bloques-completos-sesion-1.html) · [sesión 2](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-5-bloques-completos-sesion-2.html)
- Capítulo 6: [sesión 1](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-6-cuadros-latinos-sesion-1.html) · [sesión 2](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-6-cuadros-latinos-sesion-2.html)
- Capítulo 7: [sesión 1](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-7-factoriales-sesion-1.html) · [sesión 2](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-7-factoriales-sesion-2.html)
- Capítulo 9: [sesión 1](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-9-anidados-sesion-1.html) · [sesión 2](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-9-anidados-sesion-2.html)
- Capítulo 10: [sesión 1](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-10-parcelas-divididas-sesion-1.html) · [sesión 2](https://jotamao1985.github.io/Diseno_de_experimentos_UN_Bosque/diapositivas/capitulo-10-parcelas-divididas-sesion-2.html)

## Para correr el código

- R: `agricolae`, `car`, `DoE.base`, `emmeans`, `FrF2`, `multcomp`, `nlme`, `rsm`.
- Python: `numpy`, `pandas`, `patsy`, `scikit-learn`, `scipy`, `statsmodels`.

Este archivo lo escribe un guion a partir de los documentos publicados: no se edita a mano.
