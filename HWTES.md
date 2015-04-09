Pagina dedicada al metodo HWTES para los datos de precios

Para información complementaria (didactica del HWTES) se puede consultar [aqui](HWTES_didactico)

### TRIPLE EXPONENTIAL SMOOTHING (AUTOMATIZACION) ###

Definimos el proceso de uso del Alisado Exponencial (Triple) dentro del proyecto priceprofor. El objetivo es automatizar el proceso de calculo de las previsiones y acordar que informacion del modelo/prevision hay que guardar en base de datos. Esto servira luego para dibujar las previsiones desde el dia de hoy hacia el futuro

Que parametros tenemos que fijar en el Alisado Exponencial (Triple)

> Numero de dias (hacia tras) que vamos a usar para construir este modelo (2 dias)

> Numero de dias (hacia adelante) que queremos predecir con este modelo (28 dias)

Definir nuestro backtesting

> Fecha en que vamos a disponibilizar las previsiones (desde Enero de 2011 hasta hoy)

> Servicio que calcule una nueva prevision cada vez que haya datos nuevos de precios en la base de datos (maquina de calculo Cygnus y base de datos Mongolab)

Se comenta aqui la metodologia y conclusiones al aplicar el metodo predictivo HWTES que se han hido encontrando al programar y testear dicho metodo durante su desarrollo

El periodo minimo para utilizar el metodo de modelado de series temporales TES es de dos periodos (si definimos el periodo por ej como 1 mes, tendremos que coger minimo 2 meses)

En la incidencia [53](https://bitbucket.org/ekergy/priceprofor/issue/53/hwtes-convergencia) hay detalles de la implementacion del metodo con nuestro modelo de datos

Para minimizar la informacion almacenada en base de datos, se va a reducir los datos de precios anteriores al dayahead a una semana, y los datos posteriores al dayahead a dos dias (dado que al predecir hoy los dias de mañana y pasado mañana, durante el dia de hoy se conoceran los precios casados para mañana, y quedaran todavia como prevision los precios estimados para pasado mañana)

### COMENTARIOS CODIGO R ###

As a measure of the accuracy of the forecasts, we can calculate the sum of squared errors for the in-sample forecast errors, that is, the forecast errors for the time period covered by our original time series. The sum-of-squared-errors is stored in a named element of the list variable “rainseriesforecasts” called “SSE”, so we can get its value by typing:

```
#!R
> rainseriesforecasts$SSE
  [1] 1828.855
```

That is, here the sum-of-squared-errors is 1828.855.
