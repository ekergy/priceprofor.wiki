Modellingsys consiste en el desarrollo de metodos de modelado y prediccion de series temporales, para pronosticar el precio del mercado electrico diario. Actualmente se estan estudiando metodologias como el Alisado Exponencial Triple, las Redes Neuronales y la Logica Difusa, todos para abordar los mismos pronosticos. La diferencia fundamental es que los dos primeros metodos utilizan el propio precio para modelo y prediccion, mientras que la Logica Difusa es multivariable por lo que se pueden combinar el precio con otras variables y disminuir de esta forma los errores al pronosticar precios futuros.

[HWTES hotl winter triple exponential smoothing](https://github.com/ekergy/priceprofor/wiki/HWTES)

[ARNN autoregressive neural network](https://github.com/ekergy/priceprofor/wiki/ARNN)

[FRBS fuzzy rule-based systems](https://github.com/ekergy/priceprofor/wiki/FRBS)

De todos los métodos predictivos, sacamos una serie de información común, para poder compararlos y testear como funcionan, sobretodo fijándonos en el error cometido en la predicción. Usamos la base de datos de MongoDB para guardar esta información de los métodos. Aquí [mongodb](https://github.com/ekergy/priceprofor/wiki/mongodb) se puede encontrar un ejemplo de los parámetros que resumen un método, y que son almacenados en base de datos Mongo.

