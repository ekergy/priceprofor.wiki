Pagina dedicada al metodo ARNN para los datos de precios

Para información complementaria (didactica del ARNN) se puede consultar [aqui](ARNN_didactico)

[TOC]

### REDES NEURONALES ARNN (AUTOMATIZACION) ###

Aqui se explica en concreto como se ha aplicado el metodo de series temporales al modelado y prediccion del precio

Si lags2=7 el modelo se basa en esos 7 primeros valores de nuestros datos, y no modela dichos 7 datos. Hay que comprender mejor el significado de la variable lags2 (diferente al concepto del metodo HWTES). Si variamos el valor de lags2, y lo mantenemos en valores pequeños, funciona bien la ejecucion del codigo ARNN

*Working & Model*

start0 es el dia inicial, es decir, el primer dia que tenemos almacenado el nuestra base de datos

end0 es el dia que elegimos a partir del cual se estimara un mes adelante los valores del mercado

*Teste & Real*

start1 es el mismo dia que end0 dado que justo cuando acabamos de modelar, empezamos a testear

 end1 es siempre un mes mas que start1 (exactamente 4 semanas mas), periodo de las estimaciones

### PACKAGE R ###

Codigo necesario para importar el paquete arnn.R
```
#!python
f = file("/home/david/workspace/priceprofor/packagesR/arnn.R")
code = ''.join(f.readlines())
result = robjects.r(code)
```

### USO DEL PACKAGE ARNN ###

Prueba 1

* neu = 5

* lags1 = 1

* lags2 = (14 ERROR),(13 ERROR),(12 ERROR),(11 ERROR),(10 ERROR),(9 ERROR),(8 ERROR),7,(6 NO),(5 NO)

* lags2 = (4 NO),(3 ERROR),(2 NO),(1 ERROR)

Prueba 2

* neu = 6

* lags1 = 1

* lags2 = (15 ERROR),(14 ERROR),13,(12 ERROR),(11 ERROR),(10 ERROR),(9 ERROR),(8 ERROR),(7 NO),(6 NO)

* lags2 = (5 NO),(4 ERROR),(3 NO),(2 NO),(1 ERROR)

Prueba 3

* neu = 7

* lags1 = 1

* lags2 = 17,18,19,20,(21 NO),22,23,(24 NO),(25 NO),26,27,(28 NO Y TARDA)

Prueba 4

* neu = 8

* lags1 = 1

* lags2 = 18,19,20,21,(22 NO),(23 ERROR),24,25,26,(27 NO),28,(29 NO Y TARDA)

Prueba 5

* neu = 21

* lags1 = 1

* lags2 = (2 ERROR),(3 NO),(4 NO),(5 TARDA Y NO),(6 NO),(7 NO),(8 ERROR),(9 ERROR),(10 ERROR)

* lags2 = (11 ERROR),(12 ERROR),13,14(ERROR),15,(16 TARDA Y NO),(17 ERROR),18,(19 NO),20, (21 NO)

* lags2 = (22 NO),(23 TARDA Y NO),(21 TARDA Y NO),(25 TARDA Y NO),(26 NO),(27 TARDA Y NO),(28 NO)

* lags2 = (29 NO),(30 TARDA Y NO),(31 ERROR),(32 NO),(33 ERROR),(34 TARDA Y NO),(35 TARDA Y NO)

### NOTAS Y CONCLUSIONES RELEVANTES ###

Errores

* Si se cambia el valor de lags2, cambia la probabilidad de error al ejecutar el codigo

* Hay veces que al ejecutar da este error, pero si vuelves a ejecutar ya no aparece este mismo error
```
#!R
    "missing values and NaN's not allowed if 'na.rm' is FALSE"
```

Tiempo

* Cuanto menor sean los parametros neu, lags1, lags2, menos durara el tiempo de ejecucion de los calculos

* Si el valor de lags2 es 4 veces mayor que neu, la ejecucion se ralentiza considerablemente

Forecast

* A veces da un error de ejecucion en el codigo de forecast, que se resuelve disminuyendo per

* Puede que lags2 deba de tener 10 unidades mas que neu para que no de error en forecast

### COMENTARIOS CODIGO R ###

The mean error (ME) and mean percentage error (MPE) that are reported in some statistical procedures are signed measures of error which indicate whether the forecasts are biased --ie, whether they tend to be disproportionately positive or negative. Bias is normally considered a bad thing, but it is not the bottom line. Bias is one component of the mean squared error--in fact mean squared error equals the variance of the errors plus the square of the mean error. That is: MSE = VAR(E) + (ME)^2 .   Hence, if you try to minimize mean squared error, you are implicitly minimizing the bias as well as the variance of the errors.

```
#!R
f <- function(fit, argNil, argNil2, argNil3) {
ME = accuracy(fit)[1]
}
```

Don't split hairs: a model with an RMSE of 3.25 is not significantly better than one with an RMSE of 3.32. Remember that the width of the confidence intervals is proportional to the RMSE, and ask yourself how much of a relative decrease in the width of the confidence intervals would be noticeable on a plot. It may be useful to think of this in percentage terms: if one model's RMSE is 30% lower than another's, that is probably very significant. If it is 10% lower, that is probably somewhat significant. If it is only 2% better, that is probably not significant. These distinctions are especially important when you are trading off model complexity against the error measures: it is probably not worth adding another independent variable to a regression model to decrease the RMSE by only a few more percent. 

### COMENTARIOS CODIGO PYTHON ###

Codigo necesario para que la serie de tiempo ARNN coincida con la serie de tiempo HTES
la variable "lags2" debe ser menor o igual a la variable "per"

Codigo valido si los datos del modelo son fit1. Lo que ocurre es que para los datos del modelos generado he cogido "fit1" y debe de ser "fit". Teniendo en cuenta que la variable "x" de los datos tiene al principio "lags2" valores menos

```
#!python
if lags2 <= per:
    workingSetPY = workingSetPY[(per - lags2):]
    modelSetPY = modelSetPY[(per - lags2):]
    lags2 = per
else:
    pass
```

Codigo para depurar el metodo ARNN y obtener tablas con informacion util

Information about the fitted model

    #     robjects.r(
    #             '''
    #             f <- function(fit, argNil, argNil2, argNil3) {
    #             summary(fit)
    #             }
    #             ''')
    #     res_summary = funcionR(res_fit, 0, 0, 0)

In-sample errors

    # robjects.r(
    #         '''
    #         f <- function(fit, argNil, argNil2, argNil3) {
    #         accuracy(fit)
    #         }
    #         ''')
    # res_fit_accuracy = funcionR(res_fit, 0, 0, 0)

One-step forecasts

    # robjects.r(
    #         '''
    #         f <- function(fit, argNil, argNil2, argNil3) {
    #         fitted(fit)
    #         }
    #         ''')
    # fit = funcionR(res_fit, 0, 0, 0)


Accuracy and fitted

    # robjects.r(
    #         '''
    #         f <- function(vectorTS, fit1, argNil2, argNil3) {
    #         accuracy(fitted(fit1)[76:96], vectorTS[81:100])
    #         }
    #         ''')
    # res_fit1_accuracy = funcionR(workingSet, res_fit1, 0, 0)

Codigo util para salvar graficas que se dibujan en directorios indicados

Ejemplo 1

    # robjects.r(
    #         '''
    #         f <- function(vectorTS, fit1, argNil2, argNil3) {
    #         ruta=paste("/home/david/workspace/electraPROFOR/NeuralNetworks/graphicsRO/graph01WM",".png",sep="")
    #         png(filename=ruta, width=15, height=10, units="cm", res=480)
    #         plot(vectorTS)
    #         lines(fitted(fit1), col='red')
    #         grid()
    #         dev.off()
    #         }
    #         ''')
    # res_plot1 = funcionR(workingSetRO, res_fit1, 0, 0)

Ejemplo 2

    #     robjects.r(
    #             '''
    #             f <- function(fit, fit1, realSet, fore) {
    #             ruta=paste("/home/david/workspace/electraPROFOR/NeuralNetworks/graphicsRO/graph02TF",".png",sep="")
    #             png(filename=ruta, width=15, height=10, units="cm", res=480)
    #             #fore$x
    #             #fore$mean
    #             plot(fore)
    #             #lines(fitted(fit1), col="red")
    #             lines(fit$fitted, col="red")
    #             lines(realSet, col="green")
    #             grid()
    #             dev.off()
    #             }
    #             ''')
    #     res_plot2 = funcionR(res_fit, res_fit1, realSetRO, res_fore)
