Pagina dedicada al metodo ARNN para los datos de precios

Para información complementaria (didactica del ARNN) se puede consultar [aqui](ARNN_didactico)

Aqui presentamos un ejemplo base de aplicacion del metodo ARNN a series temporales

### ARNN (METODO) ###

Las redes neuronales autorregresivas ARNN se obtienen al considerar la fusión de un modelo lineal
autorregresivo con un MLP (multi linear perceptron). Su desarrollo conceptual inicial está basado en el desarrollo de un contraste estadístico de no linealidad en el que se comparan los dos modelos anteriores. No obstante, las ARNN son una importante alternativa al uso de los MLP en la predicción de series de tiempo debido a la incorporación de la componente lineal autorregresiva

El paquete ‘arnn’ implementa una red neuronal artificial y está basado en el paquete ‘forecast’ de Hyndman y Khandakar, para pronosticar varios periodos adelante, y en las funciones propias del modelo ARNN, para
crear y estimar el modelo. El paquete ‘forecast’ tiene implementaciones de otros modelos de predicción ampliamente utilizados, por lo que resulta bastante fácil contrastar los resultados con los de otros modelos alternativos

Usuarios de un servidor de Internet

Para ejemplificar el uso de la implementación ARNN, usaremos la serie del ‘número de usuarios autenticados’ en un servidor de Internet cada minuto durante cien minutos. Esta serie de tiempo se encuentra disponible en el entorno del programa R bajo la variable ‘WWWusage’

De los 100 puntos disponibles en este caso, los primeros 80 puntos se van a utilizar para estimar el modelo. Para ello creamos una variable Time Series denominada ‘x’ a partir de los datos, que contenga dichos puntos

> x <- ts(WWWusage[1:80], s = 1, f = 1)

```
#!r

Time Series:
Start = 1 
End = 80 
Frequency = 1 
 [1]  88  84  85  85  84  85  83  85  88  89  91  99 104 112 126 138 146 151 150
[20] 148 147 149 143 132 131 139 147 150 148 145 140 134 131 131 129 126 126 132
[39] 137 140 142 150 159 167 170 171 172 172 174 175 172 172 174 174 169 165 156
[58] 142 131 121 112 104 102  99  99  95  88  84  84  87  89  88  85  86  89  91
[77]  91  94 101 110
```

Ajuste de una red neuronal MLP

La red neuronal elegida usa los primeros cuatro rezagos de la serie como entrada y dos neuronas en su capa oculta. La creamos mediante una simple llamada a la función ‘arnn’ en R

> fit <- arnn(x=x, lags=1:4, isMLP=FALSE, H=2, w.max=1e-3, restarts=10, seed = 1234, lambda=0, optim.control=list(maxit=200))

Informacion sobre el modelo ajustado

La estimación numérica de los parámetros es realizada usando el algoritmo BFGS implementado en la función ‘optim’ del paquete ‘stats’, cuya ejecución es controlada con el argumento ‘optim.control’ de la función ‘arnn’

La implementación realizada permite que el algoritmo sea reiniciado varias veces de forma automática, de tal manera que ‘arnn’ devuelve el mejor modelo encontrado

> summary(fit)    

```
#!r

Method: arnn 

Call:
 arnn(x = x, lags = 1:4, isMLP = FALSE, H = 2, w.max = 0.001,  

 Call:
     restarts = 10, seed = 1234, lambda = 0, optim.control = list(maxit = 200)) 

Parameters:
            M        Wio[1]        Wio[2]        Wio[3]        Wio[4] 
  3.645739785   2.057586212  -1.662054478   0.897249655  -0.324740405 
     Wih[1,1]      Wih[2,1]      Wih[3,1]      Wih[4,1]      Wih[1,2] 
 -0.670013159  -0.668145416  -0.663879927  -0.660961037  -0.572146247 
     Wih[2,2]      Wih[3,2]      Wih[4,2]        Wbh[1]        Wbh[2] 
 -0.571156382  -0.570295218  -0.566707445  -0.005424867  -0.004652511 
       Who[1]        Who[2]           Wbo 
-29.533105155 -29.610461376   4.206157899 

Sigma^2 estimated as:  8.91769597191014

LogL:  -182.432928498831

Information Criteria:
      AK      AKc       HQ       SC 
400.8659 413.7715 417.1801 441.8458 

In-sample error measures:
                       ME    RMSE      MAE         MPE     MAPE      MASE
Training set 3.203439e-08 2.96654 2.303534 -0.07280839 1.930014 0.5651527
                    ACF1
Training set -0.01673211
```
    
Errores dentro de la muestra

Para modelos no lineales, este tipo de pronóstico debe realizarse mediante simulación numérica, ya que no existen expresiones analíticas exactas. Los estadísticos del error de ajuste pueden calcularse directamente usando la función ‘accuracy’ del paquete ‘forecast’

> accuracy(fit)

```
#!r

                       ME    RMSE      MAE         MPE     MAPE      MASE
Training set 3.203439e-08 2.96654 2.303534 -0.07280839 1.930014 0.5651527
                    ACF1
Training set -0.01673211
```

Errores fuera de la muestra

El pronóstico un periodo adelante puede calcularse para toda la serie, con el fin de evaluar el ajuste del modelo en la región de predicción extrapolativa, por fuera de la muestra de calibración de los parámetros. De esta forma, el siguiente código permite realizar esta tarea sin recalcular los parámetros

> fit1 <- arnn(x = WWWusage, model = fit)

> accuracy( fitted(fit1)[76:96], WWWusage[81:100] )

```
#!r
               ME     RMSE      MAE      MPE     MAPE
Test set 7.529124 9.895523 8.236416 4.458222 4.776821
```

One-Step dibujo modelado

Dibujamos el valor real de la serie (en color negro) y el pronóstico un periodo adelante (en color rojo) en un mismo grafico, visualizando como se ajusta el modelo estimado a los datos de reales

> plot(WWWusage)

> lines(fitted(fit1), col = 'red')

> grid()

![Rplot02.png](https://bitbucket.org/repo/xnnGjB/images/1145638698-Rplot02.png)

Multi-Step dibujo previsiones

Una metodología aceptada para la prediccion, es generar series simuladas a partir del último valor conocido y calcular el pronóstico y sus intervalos de confianza a partir de ellas. El proceso anterior se repite para un número grande de series, de tal forma que para cada periodo del horizonte de predicción se tiene una muestra numérica de posibles valores, que es igual a la cantidad de series simuladas. A partir de cada muestra de cada periodo, se obtiene el valor esperado del pronóstico y sus intervalos de confianza

El algoritmo anterior está implementado en la función ‘forecast’ del paquete ‘arnn’. Para su uso, se requiere que un modelo ya haya sido estimado

Por ejemplo, las siguientes intrucciones permiten obtener el pronóstico 20 periodos adelante (puntos restantes de los 100 en nuestro caso particular) para evaluar la capacidad de prediccion, a partir de 1000 series simuladas, así como los intervalos de confianza del 80% y 95%

> x2 <- ts(WWWusage[81:100], s = 1, f = 1)

```
#!r

Time Series:
Start = 1 
End = 20 
Frequency = 1 
 [1] 121 135 145 149 156 165 171 175 177 182 193 204 208 210 215 222 228 226 222
[20] 220

```

> fore <- forecast(fit, h=20, level=c(80,95), fan=FALSE, bootstrap=FALSE, seed=1234, npaths=1000)

> plot(forecast(fit, h=20, level=90, fan=FALSE, bootstrap=FALSE, seed=1234, npaths=1000))

> grid()

![Rplot04.png](https://bitbucket.org/repo/xnnGjB/images/2293614371-Rplot04.png)

### ARNN (ECUACIONES) ###

En esta sección se describe la arquitectura de la red neuronal. En un modelo ARNN, la variable dependiente y(t) es obtenida como una función no lineal de sus P valores pasados y(t − p) , para p = 1,..., P

![figura1.png](https://bitbucket.org/repo/xnnGjB/images/2430905719-figura1.png)

donde G(.) es la función sigmoidea adaptativa definida como

![2](https://bitbucket.org/repo/xnnGjB/images/4105318068-figura2.png)

Los parámetros del modelo: η , φ(p) , β(h) ,ω(h) , α(p,h) y M para i=1,...,P y h=1,...,H son estimados minimizando el error de regularización

![3](https://bitbucket.org/repo/xnnGjB/images/920739628-figura3.png)

En la ecuación anterior, λ es un parámetro externo definido por el usuario; e(t) son los errores entre el pronóstico y*(t) y el valor deseado y(t). T es la longitud de la serie de tiempo y(t). La última cantidad es función, únicamente, de los parámetros del modelo

![4](https://bitbucket.org/repo/xnnGjB/images/1070703123-figura4.png)

El modelo escrito en la ecuación primera que define a y*(t) , se reduce a un perceptrón multicapa imponiendo la restricción: φ(1) = φ(2) = ... = φ(p)

Igualmente, dicha red neuronal se reduce a un modelo autorregresivo imponiendo que H = 0

La arquitectura del modelo es presentada a continuacion en la Figura 1

![5](https://bitbucket.org/repo/xnnGjB/images/720009038-figura5.png)