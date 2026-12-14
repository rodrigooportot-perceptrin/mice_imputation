La imputación multivariable por ecuaciones encadenadas es un enfoque avanzado para la imputación de
datos faltantes en donde se utilizan múltiples ecuaciones de regresión aplicadas de forma iterativa. Este método estima los valores faltantes utilizando las variables disponibles en el conjunto de datos como predictores en un modelo de regresión, adaptado a la naturaleza de cada variable.

Respecto a la versión 2025, el proceso de imputación fue modificado, aprovechando de mejor manera las fortalezas de MICE. A grandes rasgos, la imputación ahora se ejecuta para cada dimensión de forma completa, utilizando todos los subindicadores que la componen para generar los valores faltantes de esta. A su vez, se añaden columnas auxiliares que varían según la dimensión, tales como población, PIB per cápita, crecimiento promedio del PIB durante los últimos 10 años, índice de desarrollo humano, entre otros. 

Las columnas auxiliares comparten elementos temáticos con la dimensión en cuestión, mientras que otros son indicadores de desarrollo general de un país. Estos valores auxiliares permiten apoyar la imputación de manera general y en casos específicos, como sucede con los países con una mayor ausencia transversal de datos al observar una dimensión completa o el conjunto de datos del ILIA en su totalidad. 


En términos mecánicos, la ejecución lleva a cabo 10 iteraciones distintas, cada una con una semilla fija para una aleatoriedad reproducible (números enteros del 0 al 9). Dentro de estas 10 iteraciones, cada una posee otras 100 iteraciones de MICE, que al terminar, entregan los valores sintéticos que sustituyen los casos de ausencia. Finalmente se promedian las 10 iteraciones iniciales, obteniendo el valor final para cada elemento ausente en la dimensión. Esta aproximación permite analizar la estabilidad de las imputaciones en cada subindicador, los casos con mayor divergencia o inestabilidad, entre otros aspectos.


----------

## 3.3. Imputación

### 3.3.1 Método MICE

La imputación multivariable por ecuaciones encadenadas es un enfoque avanzado para la imputación de datos faltantes en donde se utilizan múltiples ecuaciones de regresión aplicadas de forma iterativa. Este método estima los valores faltantes utilizando las variables disponibles en el conjunto de datos como predictores en un modelo de regresión.

MICE continúa siendo la herramienta de imputación para esta versión del ILIA porque aborda los mecanismos de ausencia de información presentes en el conjunto de datos que componen el índice.

Estos mecanismos de ausencia son: aleatoria (MAR o *missing at random*), no aleatoria (MNAR o *missing not at random*) y completamente aleatoria (MCAR o *missing completely at random*).

MAR se explica por la ausencia de datos en una columna en base a información presente en otras columnas. En este contexto, una columna es un subindicador de una dimensión, por ejemplo "Cobertura 5G" de "Factores Habilitantes". El carácter de esta ausencia se explica observando otras variables del país (presentes o externas al índice) como su disponibilidad o gobernanza de datos o la cantidad de recursos invertido en telecomunicaciones, como aquellas que indiquen una escala o desarrollo menor en relación a otros países. Por otro lado, MNAR se explica por algún fenómeno específico de la misma variable a medir o por relaciones no observadas respecto a las otras variables y requiere de un modelado explícito, siendo este un caso bastante más complejo que el primero. Un ejemplo ilustrativo suele ser la omisión de personas con altos ingresos al contestar encuestas donde se consulte este valor, donde la tendencia en estos casos es omitir una respuesta específicamente por su alto nivel de ingresos.

MICE puede abordar con mayor confianza el primer caso, ya que se apoya en los datos presentes entre columnas para generar los valores sintéticos que reemplazan las celdas vacías, mientras que el segundo caso es difícil de abordar independientemente del método de imputación elegido. En el caso del índice, esto suele ocurrir cuando un país carece de tamaños muestrales suficientes para satisfacer una medición confiable de algún fenómeno o cuando este no posee instituciones formales capaces de rastrear, medir y reportar información estructurada, ya sea por falta de recursos, impedimentos tangibles, políticas aún en desarrollo, etc.

El mecanismo de ausencia completamente aleatoria (MCAR o *missing completely at random*) no está presente en el conjunto de datos que componen el ILIA, por la naturaleza exhaustiva en la construcción de los subindicadores. Las fuentes de origen públicas o compartidas por terceros disponen de datos para diversos países, mientras que aquellos construidos desde CEPAL, CENIA, etc., se componen de valores para todos los países sujetos al estudio, y en caso de haber ausencia, se explica por elementos exógenos al índice. No existe ausencia accidental o completamente aleatoria de datos en estos casos.

Respecto a las versiones previas del ILIA, el proceso de imputación se modificó aprovechando de mejor manera las fortalezas de MICE. A grandes rasgos, la imputación ahora se ejecuta separada para cada dimensión utilizando todos los subindicadores que la componen, generando así los valores faltantes en esta. Contrario fue el caso de las versiones anteriores, donde se seleccionaban subindicadores específicos, caso a caso, para imputar. Esto desaprovechaba las características de MICE, disminuyendo también su efectividad.

Se estableció MICE como el único criterio de imputación matemático, eliminando la versión simplificada de vecino más cercano por PIB per cápita implementada en las versiones anteriores. Este último método no era adecuado para reflejar la naturaleza de un país, ya que obviaba múltiples aristas asociadas a la composición del PIB per cápita de una nación.

A su vez, se añaden predictores auxiliares que varían según la dimensión, tales como población, PIB per cápita, índice de desarrollo humano, entre otras. Estas "columnas" auxiliares pueden compartir elementos temáticos con la dimensión en cuestión o ser indicadores del desarrollo general de un país. Estos valores auxiliares apoyan la imputación de manera global, también fortaleciendo el proceso en casos específicos, como sucede en países con mayor ausencia transversal en sus datos.

Para adecuarlas al intervalo de puntajes del ILIA, que es la escala en que se imputan los datos faltantes, estas columnas auxiliares se normalizan a mínimo-máximo efectivo entre 0 y 100 desde su valor bruto. Cuando estas variables auxiliares provienen originalmente en esta escala, no es necesario transformarlas.

**Cuadro 9. Variables auxiliares para apoyar la imputación**

> ⚠️ **Verificar contra el PDF:** el texto de esta tabla se extrajo con las columnas desalineadas, por lo que solo se completaron las celdas que se pudieron leer con certeza. Las celdas marcadas con `?` deben confirmarse con el documento original.

| Variable auxiliar | Tipo de variable | Factores habilitantes | I+D+A | Gobernanza |
|---|---|---|---|---|
| Población 2025 | Discreta | Utilizada | Utilizada | Utilizada |
| PIB dólar constante 2015 | Continua | Utilizada | Utilizada | ? |
| Crecimiento PIB promedio de últimos 5 años (2021 - 2025) | Continua | Utilizada | Utilizada | ? |
| Índice de desarrollo humano 2023 | Continua | Utilizada | Utilizada | ? |
| NRI 2025 Access | Continua | ? | ? | ? |
| NRI 2025 Individuals | Continua | ? | ? | ? |
| GII 2025 Business Sophistication | Continua | ? | ? | ? |
| GII 2025 Knowledge Technology Outputs | Continua | ? | ? | ? |
| Promedio World Governance Indicators Banco Mundial | Continua | ? | ? | ? |

*Fuente: Elaboración propia.*

**Cuadro X. Valores específicos de columnas auxiliares**

> 🖼️ **Placeholder:** tabla con los valores por país (Argentina a Venezuela) de las columnas: PIB dólar constante 2015 (miles de millones), Crecimiento PIB promedio 2021–2025, NRI 2025 Access, NRI 2025 Individuals, GII 2025 Business Sophistication, GII 2025 Knowledge Technology Outputs, Promedio World Governance Indicators Banco Mundial e Índice de desarrollo humano 2023. Copiar desde el PDF original (la extracción de texto de esta tabla salió desordenada).

*Fuente: Elaboración propia.*

---

En términos mecánicos, la ejecución lleva a cabo 10 ciclos o "intentos" distintos, cada uno con una semilla específica para una aleatoriedad reproducible. Una semilla es un parámetro que permite reproducir exactamente los resultados de un experimento con componentes aleatorios y puede definirse de manera arbitraria. En este caso, las semillas son números enteros desde 0 a 9.

Dentro de uno de estos 10 ciclos, MICE corre con 100 iteraciones, que al converger y combinarse, entregan los valores sintéticos que sustituyen los casos de ausencia. Finalmente se promedian los resultados a partir de los 10 ciclos, obteniendo el valor final para cada elemento ausente.

La ejecución de 10 intentos separados de MICE permite analizar la estabilidad y dispersión de las imputaciones en cada subindicador al variar la semilla con que el método ajusta su modelo estimador. Cada uno de estos 10 ciclos produce un conjunto plausible de valores imputados y esencialmente distintos en aleatoriedad gracias a la semilla, tomando en cuenta efectivamente la incertidumbre inherente de este ejercicio. Si bien es posible elegir el valor de la media de la distribución posterior para los coeficientes de la regresión, sin un proceso de muestreo, indicar un valor "exacto" para una celda ausente es una medida con mayor incertidumbre sin conocer el intervalo en donde puede existir. Esto será detallado más adelante en el relato.

A continuación se presenta como ejemplo un fragmento de código utilizado para la imputación de la dimensión de factores habilitantes. El resultado muestra el valor imputado promedio para cada subindicador a partir de los ciclos, junto con su desviación estándar para comprender qué tan disperso es este valor después de ejecutar el experimento repetidas veces.

**Código 1: Ejemplo MICE en Python para Factores Habilitantes**

```python
# merged_fh es el dataframe de la dimensión, unido a las columnas auxiliares
columns = list(merged_fh.columns)
original_nans = merged_fh.isnull()
imputed_values_comparison = {}

for seed in range(0,10):  # <-- semillas de números enteros del 0 al 9
    print(f"Processing with random_state = {seed}...")
    imputer = IterativeImputer(
        max_iter=100,
        sample_posterior=True,  # <-- valor True activa la aleatoriedad en el muestreo de la
                                #     distribución posterior de probabilidad para cada iteración
        random_state=seed,      # <-- semilla
        min_value=0, max_value=100)  # <-- se fijan valores mín y máx posible, puntajes entre 0 y 100

    imputed_data_array = imputer.fit_transform(merged_fh[columns])
    imputed_df_current = pd.DataFrame(imputed_data_array, columns=columns,
                                      index=merged_fh.index)
    imputed_nans_for_seed = imputed_df_current[original_nans].stack()
    imputed_values_comparison[f'Imputed_Seed_{seed}'] = imputed_nans_for_seed
    print(f"\tNumber of imputed values for original NaNs: {len(imputed_nans_for_seed)}")

comparison_df = pd.DataFrame(imputed_values_comparison)
comparison_df["std_of_all_seeds"] = comparison_df.std(axis=1)
comparison_df["avg_of_all_seeds"] = comparison_df.mean(axis=1)
comparison_df = comparison_df.sort_values(by="std_of_all_seeds", ascending=False)

print("\nComparación de valores imputados para datos originalmente ausentes con múltiples semillas:")
display(comparison_df[["std_of_all_seeds", "avg_of_all_seeds"]])
```

*Fuente: Elaboración propia.*

---

MICE requiere un modelo estimador para imputar. Este modelo es un elemento clave, que al ser ajustado en cada iteración interna del método, logra generar los valores sintéticos para las ausencias de una columna, basándose en los valores existentes de las otras columnas disponibles.

Cabe destacar que la desviación estándar antes mencionada no es sinónimo directo de incertidumbre por escasez de datos para algunos países, es más bien un reflejo de la incertidumbre restante producto del trabajo del estimador, cuando este toma tanto los datos existentes como el ruido observado en estos. En este contexto, el ruido es definido como una variable aleatoria calculada por el estimador.

El estimador predeterminado implementado por la librería scikit-learn de Python es el modelo `BayesianRidge`, basado en inferencia bayesiana, capaz de manejar valores continuos y abordar colinealidad entre las columnas, fenómeno presente en los conjuntos a imputar por compartir similitudes temáticas o una misma fuente de datos como origen, estimable y expresable cuantitativamente (de una manera indirecta y con menor profundidad) al observar las matrices de correlación de Pearson y/o Spearman entre subindicadores.

Considerando lo anterior, este estimador es más adecuado que otras opciones disponibles al tomar en cuenta el tamaño completo de la matriz por imputar. Dado que cada dimensión tiene un tamaño aproximado de 20 observaciones o "filas" (países) y 40 predictores o "columnas" (subindicadores), este tamaño total de 20 x 40 no es suficiente para otros estimadores disponibles en la librería como `RandomForest` o regresión lineal/OLS, pudiendo sobreajustarse a causa de lo anterior.

`BayesianRidge` suple esta carencia regularizando el tamaño de las matrices invertidas, evitando generar una matriz singular que impida matemáticamente obtener un valor para la media de la distribución posterior, al añadir el componente de precisión $\lambda$ al cálculo de inversión de matriz. También lidia con los casos de alto error estándar o alta varianza (en donde las 20 observaciones no bastan para esparcir suficiente información diferente entre columnas), por la reducción natural de este estimador al favorecer coeficientes pequeños (pesos asociados a cada predictor de la regresión) que se explican por la correlación o colinealidad ya existente entre los predictores. Estos coeficientes más conservadores tienden a colapsar las predicciones de MICE hacia la media de un predictor como una medida de bajo riesgo.

Estos coeficientes componen un modelo de regresión lineal para un predictor de la siguiente manera:

$$A = \beta_1 B + \beta_2 C + \beta_3 D + \dots + \beta_n X_n + \beta_0$$

En este modelo de regresión lineal, $A$ es un predictor, mientras que $B$, $C$, $D$, $X_n$ … corresponden a otros predictores. Los coeficientes $\beta$ son calculados por el estimador y asignan una influencia o peso a cada predictor al modelar $A$.

Cada $\beta$ posee una distribución relacionada con el resto de coeficientes y componen la media de la distribución posterior de probabilidad que se observa en la siguiente fórmula:

$$\bar{\beta}_{post} = (\beta_1, \beta_2, \dots, \beta_n)_{post} = \alpha \, \Sigma_\beta \, X^T y$$

donde la covarianza es

$$\Sigma_\beta = (\alpha X^T X + \lambda I)^{-1}$$

$\lambda$ pertenece al coeficiente de regularización ($\lambda I$) añadido por `BayesianRidge`. Concretamente, $\lambda$ es la precisión (varianza inversa) de los priors (datos existentes, en este ejercicio los predictores) y proviene de uno de los supuestos del modelo, una distribución gaussiana centrada en cero:

$$\beta \sim \mathcal{N}(0, \lambda^{-1} I) \tag{1}$$

Al crecer $\lambda$, se reduce el componente $\Sigma_\beta$ en la fórmula de la posterior, acercando la media de esta a un valor más pequeño o conservador, evitando disparar imputaciones a extremos a causa de la colinealidad entre subindicadores. Es este el apartado que favorece la aparición de coeficientes más pequeños.

Detallando $\alpha$, este proviene de un modelo de regresión lineal bayesiano (verosimilitud) y corresponde a la precisión del ruido o error residual del modelo de regresión a partir de los datos. Al decrecer $\alpha$, el modelo indica mayor ruido, inclinándose a generar coeficientes más bajos por la mayor dispersión en las varianzas.

$$y \mid X, \beta \sim \mathcal{N}(X\beta, \alpha^{-1} I) \tag{2}$$

$\lambda$ y $\alpha$ son estimados por `BayesianRidge` optimizando la siguiente función integral de verosimilitud marginal siguiendo un proceso tipo II de máxima verosimilitud:

$$p(y \mid X, \lambda, \alpha) = \int p(y \mid X, \beta, \alpha) \, p(\beta \mid \lambda) \, d\beta$$

Tanto (1) como (2) distribuyen de manera gaussiana y juntas componen la distribución posterior de probabilidad que también distribuye gaussianamente:

$$p(\beta \mid X, y) = \mathcal{N}(\bar{\beta}_{post}, \Sigma_\beta) \tag{3}$$

Finalmente, una celda ausente a imputar se calcula tal como sigue:

$$\hat{y}_j = X_j \cdot \beta_{muestreado} + \epsilon, \qquad \epsilon \sim \mathcal{N}(0, \alpha^{-1})$$

Para la fila $j$, el valor imputado $\hat{y}_j$ se obtiene a partir del producto punto entre los valores de los predictores $X_j$, el coeficiente $\beta_{muestreado}$ extraído aleatoriamente de la distribución posterior de probabilidad y sumado a un $\epsilon$ desde la distribución de la varianza ($\alpha^{-1}$) del ruido.

A partir de esta última distribución (3) es que `IterativeImputer`, con el parámetro `sample_posterior = True`, puede tomar un valor aleatorio $\beta_{muestreado}$ para un coeficiente a partir de la distribución de la posterior, evitando quedarse solamente con la media $\bar{\beta}_{post}$ (estimación puntual) de esta distribución, incluso si cambiase la semilla de aleatoriedad. Este ejercicio estocástico de tomar muestras de la distribución posterior de probabilidad es un camino más adecuado para atender la incertidumbre de las imputaciones.

De tener un $\beta_{post}$ fijo en un proceso determinístico, esto inutilizaría la agrupación encargada de reunir los valores que cada imputación puede tomar, permitiendo analizar la dispersión o varianza de estos coeficientes. Si bien promediar distintas instancias imputaciones con diferentes $\beta_{muestreado}$ entrega un valor tendiente a $\bar{\beta}_{post}$, obtener este valor sin observar la dispersión previa impediría comprender cuáles imputaciones son más o menos sensibles según la falta de información que cada país presenta.

Ciertos subindicadores del índice ilustran la evolución del proceso de imputación. Configurando una sola semilla como ejemplo y activando el parámetro que toma muestras de la distribución posterior para los coeficientes de regresión, en la primera figura se observan subindicadores con valores relativamente estables para ejecuciones de MICE ajustadas con un número de iteraciones desde 1 a 30.

> 🖼️ **Placeholder – Figura (página 20 del PDF):** trayectorias de valores imputados por iteración (1 a 30) para subindicadores con **poca dispersión**.
>
> `![Subindicadores con valores imputados estables](img/mice_estables.png)`

Estos presentan poca dispersión, mientras que en la segunda figura se observan trayectorias con gran dispersión y mayor volatilidad. Esto sucede porque en cada ejecución, `BayesianRidge` toma distintos $\beta_{muestreado}$ desde la distribución de la posterior. Estos gráficos no representan convergencia a través de las iteraciones, muestran el tamaño que esta distribución toma: mientras la curva sea más volátil, se debe a una mayor varianza en los valores imputados.

> 🖼️ **Placeholder – Figura (página 21 del PDF):** trayectorias de valores imputados por iteración para subindicadores con **gran dispersión y volatilidad**.
>
> `![Subindicadores con valores imputados volátiles](img/mice_volatiles.png)`

Al ajustar el parámetro `sample_posterior = False`, sí se observa la convergencia propiamente tal de las imputaciones a sus estimaciones puntuales provenientes desde los coeficientes de regresión $\bar{\beta}_{post}$.

Nótese que, aunque los valores converjan a un número fijo y estable mientras se ejecuten el resto de iteraciones, su dispersión a partir del muestreo de los coeficientes desde la distribución posterior de probabilidad no es visible como en los gráficos anteriores.

Este proceso se dificulta a medida que un país carece de más información, ya que MICE tiene menos elementos en los que apoyarse para reducir la incertidumbre de los valores imputados. En la siguiente tabla se encuentran los porcentajes de ausencia para las dimensiones del índice.

**Cuadro X. Porcentaje de ausencia de datos en cada dimensión para los países del índice**

| País | Factores Habilitantes | I+D+A | Gobernanza | Total ILIA 2026 |
|---|---:|---:|---:|---:|
| Argentina | 0,0 | 0,0 | 0,0 | 0,0 |
| Bolivia | 10,2 | 10,0 | 0,0 | 7,1 |
| Brasil | 0,0 | 0,0 | 0,0 | 0,0 |
| Chile | 0,0 | 0,0 | 0,0 | 0,0 |
| Colombia | 0,0 | 2,5 | 0,0 | 0,8 |
| Costa Rica | 2,0 | 0,0 | 0,0 | 0,8 |
| Cuba | 38,8 | 30,0 | 8,1 | 27,0 |
| Ecuador | 4,1 | 2,5 | 0,0 | 2,4 |
| El Salvador | 12,2 | 5,0 | 0,0 | 6,3 |
| Guatemala | 2,0 | 5,0 | 5,4 | 4,0 |
| Honduras | 16,3 | 10,0 | 0,0 | 9,5 |
| Jamaica | 14,3 | 15,0 | 0,0 | 10,3 |
| México | 0,0 | 0,0 | 0,0 | 0,0 |
| Panamá | 6,1 | 2,5 | 0,0 | 3,2 |
| Paraguay | 12,2 | 5,0 | 0,0 | 6,3 |
| Perú | 0,0 | 0,0 | 0,0 | 0,0 |
| República Dominicana | 6,1 | 10,0 | 0,0 | 5,6 |
| Trinidad y Tobago | 18,4 | 15,0 | 0,0 | 11,9 |
| Uruguay | 6,1 | 0,0 | 0,0 | 2,4 |
| Venezuela | 14,3 | 10,0 | 8,1 | 11,1 |

*Fuente: Elaboración propia.*

Las principales debilidades del estimador elegido (`BayesianRidge`) involucran el supuesto de linealidad aproximada en los datos de entrada, una distribución normal para el ruido gaussiano en la distribución de verosimilitud (otra de las suposiciones del modelo) y una varianza constante para este. Esto trae como consecuencia la posible generación de valores imputados fuera de las cotas 0 y 100 por parte del modelo condicional de probabilidad.

Lo último es mitigado parcialmente al establecer un límite inferior y superior para las imputaciones como parámetros dentro del código en el objeto `IterativeImputer`, junto con una revisión manual de los casos de mayor dispersión, indagando si los valores generados son factibles o plausibles al considerar otras cualidades ya conocidas de los países, evitando asignar imputaciones sub o sobreestimadas bajo una mirada exclusivamente mecánica del ejercicio matemático. De suceder lo anterior, se discute añadir otros predictores auxiliares que ayuden a ajustar estos resultados.

Una deficiencia de esta mitigación es la distorsión de los valores de desviación estándar al promediar el resultado de los 10 intentos de MICE. Estos límites inferior y superior efectúan un corte o truncamiento sobre un $\hat{y}_j$ cuando este excede dichos límites. De no cortar estos valores, se observaría la dispersión no distorsionada con sus números originales que el método sin cota inferior y superior entregaría. Parte de este fenómeno se observa en los gráficos anteriores, donde algunas trayectorias se mantienen estables en los límites 0 y 100.

El supuesto de linealidad es mucho más complejo de abordar. Distintos subindicadores pueden presentar distintos tipos de relaciones, como monotónicas lineales/no-lineales, o incluso no-monotónicas con patrones menos comunes, como la forma de U. A su vez, el tamaño pequeño de observaciones (20 o menos países, dependiendo del subindicador) dificulta encontrar relaciones claras entre ellos, puesto que elementos que guíen este proceso, como los coeficientes de correlación de Pearson o Spearman, son estimaciones con una varianza sensible a causa de este tamaño (recordar que en este ejercicio, el número de observaciones disponible es menor que el número de predictores).

Luego, viendo los datos de manera conjunta, la regresión del estimador que modela la relación entre subindicadores es una combinación lineal de estos, lo que es más complejo que la mera linealidad entre pares de subindicadores. No obstante, cada variable incompleta tiene su propio modelo con sus propios coeficientes, variando la intensidad o naturaleza de su relación respecto a las otras variables. Esta fortaleza, mediante el encadenamiento de MICE a través de múltiples iteraciones, es lo que permite capturar relaciones más complejas que una sola regresión puede lograr, atenuando algunas de las limitaciones anteriormente mencionadas.

El ejercicio de imputación de elementos ausentes está ligado inherentemente a incógnitas difíciles de calcular o ajustar. Los valores desconocidos habitan en un rango que se estima plausible, pero generado exclusivamente con los datos disponibles en este ejercicio, arrastrando un sesgo de diseño. Es por esto que los resultados deben entenderse como una aproximación, considerando las restricciones sujetas a los datos, sus formas de distribución, las relaciones entre estos, así como las suposiciones que el modelo de imputación requiere, entre otros aspectos.




