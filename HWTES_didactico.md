Aqui presentamos un ejemplo base de aplicacion del metodo HWTES a series temporales

http://a-little-book-of-r-for-time-series.readthedocs.org/en/latest/src/timeseries.html

### HOLT-WINTERS (METODO) ###

Como ejemplo tomaremos el archivo .dat siguiente, que contiene las ventas mensuales de una tienda de recuerdos en un centro turístico de playa en Queensland, Australia, en enero 1987 hasta diciembre 1993. Podemos leer los datos en R, escribiendo

> souvenir <- scan("http://robjhyndman.com/tsdldata/data/fancy.dat")

Read 84 items

> souvenirtimeseries <- ts(souvenir, frequency=12, start=c(1987,1))

```
#!r

           Jan       Feb       Mar       Apr       May       Jun       Jul
1987   1664.81   2397.53   2840.71   3547.29   3752.96   3714.74   4349.61
1988   2499.81   5198.24   7225.14   4806.03   5900.88   4951.34   6179.12
1989   4717.02   5702.63   9957.58   5304.78   6492.43   6630.80   7349.62
1990   5921.10   5814.58  12421.25   6369.77   7609.12   7224.75   8121.22
1991   4826.64   6470.23   9638.77   8821.17   8722.37  10209.48  11276.55
1992   7615.03   9849.69  14558.40  11587.33   9332.56  13082.09  16732.78
1993  10243.24  11266.88  21826.84  17357.33  15997.79  18601.53  26155.15
           Aug       Sep       Oct       Nov       Dec
1987   3566.34   5021.82   6423.48   7600.60  19756.21
1988   4752.15   5496.43   5835.10  12600.08  28541.72
1989   8176.62   8573.17   9690.50  15151.84  34061.01
1990   7979.25   8093.06   8476.70  17914.66  30114.41
1991  12552.22  11637.39  13606.89  21822.11  45060.69
1992  19888.61  23933.38  25391.35  36024.80  80721.71
1993  28586.52  30505.41  30821.33  46634.38 104660.67

```

Para trazar la serie temporal de las ventas mensuales de la tienda, el codigo sería

> plot.ts(souvenirtimeseries)

![datos.png](https://bitbucket.org/repo/xnnGjB/images/2196074152-datos.png)

En este caso, parece que un modelo estandar de alisado exponencial (aditivo) no es apropiado para describir esta serie de tiempo, ya que el tamaño de las fluctuaciones estacionales (y las fluctuaciones aleatorias) parece aumentar con el nivel de la serie de tiempo. Por lo tanto, necesitamos transformar la serie de tiempo, con el fin de obtener una nueva serie temporal que se pueda describir mediante un modelo aditivo

Por ejemplo, calculamos el logaritmo natural de los datos originales

> logsouvenirtimeseries <- log(souvenirtimeseries)

> plot.ts(logsouvenirtimeseries)

![datos2.png](https://bitbucket.org/repo/xnnGjB/images/266347904-datos2.png)

Ahora podemos ver que el tamaño de las fluctuaciones estacionales (y las fluctuaciones al azar) en la serie de tiempo aplicando log, parecemás o menos constante en el tiempo, y no dependen del nivel de la serie

Dada una serie temporal, esta se puede describir mediante un modelo aditivo estudiando el aumento (o la disminucion) de la tendencia y lacionalidad. A partir de aqui, podemos utilizar el metodo Holt-Winters (Triple) Exponencial Smoothing para hacer predicciones de los valoresla serie, a corto plazo de tiempo

> souvenirtimeseriesforecasts <- HoltWinters(logsouvenirtimeseries)

Error Sum of Squares (SSE)

> souvenirtimeseriesforecasts$SSE

**Repasando la precision de los tres metodos estadisticos**

**1)** Simple (**Simple**) Exponencial Smoothing nos daba un nivel o linea horizontal de prediccion de la serie

**2)** Mas fino Holt (**Doble**) Exponencial Smoothing nos proporcionaba un nivel con pendiente para las estimaciones de la serie

**3)** Realmente preciso Holt-Winters (**Triple**) Exponencial Smoothing nos proporciona una grafica curva que nos permite comparar fielmente valores originales con pronosticados

Holt-Winters Exponencial Smoothing estima el nivel, la pendiente y la componente estacional en el instante de tiempo actual. El suavizado exponencial es controlado por tres parámetros: alfa (para las estimaciones del nivel), beta (pendiente de la componente de tendencia), y gamma (componente estacional)

Los parámetros alfa, beta y gamma tienen todos valores comprendidos entre 0 y 1. Si dichos valores están cerca de 0, significa que las observaciones más recientes tienen relativamente poco peso, al hacer previsiones sobre los valores futuros

Para hacer previsiones, podemos ajustar el modelo predictivo utilizando la función HoltWinters() que esta implementada una libreria de codigo R-OBJECTS. Tomamos como ejemplo el ajuste de un modelo predictivo para el registro de las ventas mensuales en la tienda de articulos de recuerdo. Los valores que obtengamos para discutir, seran resultado de una simulacion

**Los valores estimados de alfa, beta y gamma son 0.41, 0.00, y 0.96 respectivamente**

**ALFA**
El valor de alfa (0.41) es relativamente bajo, lo que indica que la estimación del nivel, en el instante de tiempo actual, se basa a la vez en observaciones recientes y en algunas observaciones en el pasado más distantes

**BETA**
El valor de beta es 0,00, lo que indica que la estimación de la pendiente de la componente de tendencia no se actualiza durante la serie temporal, y por lo tanto se establece igual a su valor inicial. Esto es intuitivo, ya que el nivel cambia bastante en la serie de tiempo, pero la pendiente de la componente de tendencia sigue siendo más o menos la misma para este ejemplo

**GAMMA**
El valor de gamma (0.96) es alto, lo que indica que la estimación de la componente estacional en el instante de tiempo actual, se basa sóloobservaciones muy recientes

Vemos en el gráfico que el método exponencial de Holt-Winters es acertado en la predicción de los picos estacionales, que ocurren aproximadamente en noviembre de cada año

> plot(souvenirtimeseriesforecasts)

![figura2.jpg](https://bitbucket.org/repo/xnnGjB/images/517500677-figura2.jpg)

Leyenda de la grafica

Serie de tiempo original con una línea de color negro

Serie de tiempo con valores pronosticados con una línea de color rojo

Para hacer previsiones de tiempos futuros no incluidos en la serie de tiempo original, usamos forecast.HoltWinters() que es una función de la libreria forecast. Por ejemplo, imaginemos que tenemos como datos originales la venta de articulos de recuerdo de enero 1987 a diciembreSi quisiéramos hacer previsiones por ejemplo de enero de 1994 hasta diciembre de 1998 (48 meses más), y trazar las previsiones, los podriamos
hacer con la libreria forecast

> library('forecast')

> souvenirtimeseriesforecasts2 <- forecast.HoltWinters(souvenirtimeseriesforecasts, h=48)

> plot.forecast(souvenirtimeseriesforecasts2)

![figura3.jpg](https://bitbucket.org/repo/xnnGjB/images/250035311-figura3.jpg)

Leyenda de la grafica

Los pronósticos se muestran como una línea azul

Las zonas de sombra de color azul claro muestran intervalos de un 80% de confianza

Las zonas en azul mas intenso son los intervalos de predicción del 95% de confianza

Podemos investigar si el modelo de predicción se puede mejorar mediante la comprobación de las muestras en los errores de pronóstico muestran autocorrelaciones no nulos en retardos 1-20, haciendo una autocorrelación y la realización de la prueba de Ljung-Box


### HOLT-WINTERS (ECUACIONES) ###

La función "Y" del alisado exponencial intenta encontrar los valores óptimos de , , , reduciendo en cada paso al mínimo el error cuadratico d(Son NULL de modo predeterminado. El parametro "optimize" será utilizado para el caso de un solo parámetro. El parametro "optim" en caso contrario)

**Para los modelos estacionales, se inician los valores de a, b y s infieridos mediante la realización de una descomposición simple en tendencia y componente estacional, utilizando medias móviles (véase la función "descompose")**

**1)** En los primeros períodos start.periods se utiliza una regresión lineal simple en el componente de tendencia para el nivel y la tendencia de partida

**2)** Para los modelos de nivel de tendencia (sin componente estacional), los valores iniciales de a y b son x [2] y x [2] - x [1], respectivamente

**3)** En el caso de solo usar el nivel al modelar (suavizado exponencial ordinario), el valor inicial es x [1]

Los datos de x están obligados a ser distintos de cero para un modelo multiplicativo, pero ademas se espera ademas que sean todos positivos

![datos3.png](https://bitbucket.org/repo/xnnGjB/images/2808015549-datos3.png)


### HOLT-WINTERS (VALIDACION) ###

Podemos investigar si el modelo de predicción se puede mejorar, comprobando si las muestras en los errores de pronóstico muestran autocorrelaciones no nulos en retardos 1-20, haciendo una autocorrelación y realizando la prueba de Ljung-Box

> acf(souvenirtimeseriesforecasts2$residuals, lag.max=20)

> Box.test(souvenirtimeseriesforecasts2$residuals, lag=20, type="Ljung-Box")

![figura4.jpg](https://bitbucket.org/repo/xnnGjB/images/2713332284-figura4.jpg)

La autocorrelación nos indica de que las autocorrelaciones para los errores de pronóstico en los input de muestra, no superan los límitessignificación para retardos 1-20. Por otra parte, el valor de p para la prueba de Ljung-Box es de 0,6, lo que indica que hay poca evidenciaautocorrelación distinta de cero en retardos 1-20

Podemos comprobar si los errores de pronóstico tienen varianza constante en el tiempo (haciendo un gráfico de tiempo de los errores de pronóstico). Y tambien verificar si tienen una distribución normal con media cero (dibujando un histograma, con la curva normal superpuesta)

Pinta un grafico de tiempo

> plot.ts(souvenirtimeseriesforecasts2$residuals)

En el gráfico de tiempo, parece razonable que los errores de pronóstico tengan varianza constante en el tiempo

![figura5.jpg](https://bitbucket.org/repo/xnnGjB/images/2821941809-figura5.jpg)

Para comprobar si los errores de pronóstico se distribuyen normalmente con media cero, podemos trazar un histograma de los errores de previsión, con una curva normal superpuesta que se tiene media cero y la misma desviación estándar que la distribución de los errores de previsión. Para ello, podemos definir una función de R "plotForecastErrors ()", como vemos a continuación

> plotForecastErrors <- function(forecasterrors) { # make a histogram of the forecast errors: mybinsize <- IQR(forecasterrors)/4 mysd <- sd(foreca
sterrors) mymin <- min(forecasterrors) - mysd*5 mymax <- max(forecasterrors) + mysd*3 # generate normally distributed data with mean 0 and
standard deviation mysd mynorm <- rnorm(10000, mean=0, sd=mysd) mymin2 <- min(mynorm) mymax2 <- max(mynorm) if (mymin2 < mymin) {
mymin <- mymin2 } if (mymax2 > mymax) { mymax <- mymax2 } # make a red histogram of the forecast errors, with the normally distributed data
overlaid: mybins <- seq(mymin, mymax, mybinsize) hist(forecasterrors, col="red", freq=FALSE, breaks=mybins) # freq=FALSE ensures the area
under the histogram = 1 # generate normally distributed data with mean 0 and standard deviation mysd myhist <- hist(mynorm, plot=FALSE, brea
ks=mybins) # plot the normal curve as a blue line on top of the histogram of forecast errors: points(myhist$mids, myhist$density, type="l", col="blu
e", lwd=2) }

Pinta un grafico tipo histograma

> plotForecastErrors(souvenirtimeseriesforecasts2$residuals)

Desde el histograma de los errores de previsión, parece de nuevo razonable que los errores de predicción tengan una distribución normal con media cero

![figura6.jpg](https://bitbucket.org/repo/xnnGjB/images/3219276947-figura6.jpg)

Por lo tanto, hay poca evidencia de autocorrelación en retardos 1-20 para los errores de pronóstico, y los errores de pronóstico parece que se distribuyen normalmente con media cero y varianza constante en el tiempo. Esto sugiere que Holt-Winters (Triple) Exponencial Smoothing proporciona un modelo predictivo adecuado del registro de las ventas en la tienda de articulos de recuerdo, que probablemente no se puede mejorar (salvo con tecnicas avanzadas). Por otra parte, los supuestos en que se basan intuitivamente los intervalos de predicción son probablemente válidos

 
### HOLT-WINTERS (ERRORES) ###

El error que utilizamos como indicador es el Error Cuadratico Medio. No obstante, se han implementado en codigo Python otros errores, que nos pueden aportar nueva informacion al discutir los resultados estadisticos, obtenidos al hacer las predicciones de una serie temporal

Seguidamente se exponen las formulas referidas a dichos errores

> Error Cuadratico Medio: ECM = sqrt{ suma[ (float(x2)-float(x1))**2 ] / N }

> Error Aritmetico Medio: EAM = suma[ abs(float(x2)-float(x1)) ] / N

> Error Geometrico Medio: EGM = producto[ abs(float(x2)-float(x1)) ] ** (1.0 / N)

> Error Harmonico Medio: EHM = { 1 / suma[ 1/(abs(float(x2)-float(x1))) ] } * N

> Error Manhattan: EM = [ float(x2)-float(x1) ]