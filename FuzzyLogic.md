Pagina dedicada al metodo FuzzyLogic para los datos de precios

Para información complementaria (didactica del FuzzyLogic) se puede consultar aqui

Aqui presentamos un ejemplo base de aplicacion del metodo FuzzyLogic a series temporales

Este método se basa en la lógica difusa y queremos resolver el problema por regresion. El paquete de R de nombre FRBS implementa reglas de lógica difusa que usaremos para predecir el precio del mercado eléctrico diario. Aquí exponemos un ejemplo sencillo usando como conjunto de datos GasFurnance.dt que contiene dos variables de entrada y una variable de salida. Es importante entender paso a paso el problema, por lo que iremos comentando las lineas

> library(frbs)

##### Input data
###### Datos de entrada. Usa el conjunto de datos GasFurnance.dt para luego dividir los datos en dos conjuntos, uno de entrenamiento data.train y otro conjunto de datos de prueba data.tst.

> data(frbsData)

> data.train <- frbsData$GasFurnance.dt[1 : 204, ]

> data.fit <- data.train[, 1 : 2]

> data.tst <- frbsData$GasFurnance.dt[205 : 292, 1 : 2]

> real.val <- matrix(frbsData$GasFurnance.dt[205 : 292, 3], ncol = 1)

###### Definimos los intervalos de los datos en range.data

> range.data <- matrix(c(-2.716, 2.834, 45.6, 60.5, 45.6, 60.5), nrow=2)

##### Set the method and its parameters
###### Establecemos el método y sus parámetros, por ejemplo , utilizamos el método de agrupación sustractivo SBC que maneja las tareas de regresión

> method.type <- "SBC"

> control <- list(r.a = 0.5, eps.high = 0.5, eps.low = 0.15, name = "Sim-0")

##### Generate fuzzy model
###### Paso de aprendizaje: Generar un modelo FRBS

> object <- frbs.learn(data.train, range.data, method.type, control)

##### Fitting step

> res.fit <- predict(object, data.fit)

##### Predicting step
###### La predicción de un paso hacia delante: Predicción para datos nuevos

> res.test <- predict(object, data.tst)

##### Display the FRBS model

> summary(object.reg)

##### Plot the membership functions

> plotMF(object.reg)

##### Error calculation

> y.pred <- res.test

> y.real <- real.val

> bench <- cbind(y.pred, y.real)

> colnames(bench) <- c("pred. val.", "real. val.")

> print("Comparison SBC Vs Real Value on Gas Furnace Data Set")

> print(bench)

###### Los residuos son los errores absolutos entre los valores real y predicho
###### Error Cuadratico Medio MSE
###### Raiz del Error Cuadratico Medio RMSE
###### Error Absoluto Porcentual Promedio Simétrico SMAPE

> residuals <- (y.real - y.pred)

> MSE <- mean(residuals^2)

> RMSE <- sqrt(mean(residuals^2))

> SMAPE <- mean(abs(residuals)/(abs(y.real) + abs(y.pred))/2)*100

> err <- c(MSE, RMSE, SMAPE)

> names(err) <- c("MSE", "RMSE", "SMAPE")

> print("Error Measurement: ")

> print(err) 

##### Comparing between simulation and real data

> op <- par(mfrow = c(2, 1))

> x1 <- seq(from = 1, to = nrow(res.fit))

> result.fit <- cbind(data.train[, 3], res.fit)

> plot(x1, result.fit[, 1], col="red", main = "Gas Furnance: Fitting phase (the training data(red) Vs Sim. result(blue))", type = "l", ylab = "CO2")

> lines(x1, result.fit[, 2], col="blue")

> result.test <- cbind(real.val, res.test)

> x2 <- seq(from = 1, to = nrow(result.test))

> plot(x2, result.test[, 1], col="red", main = "Gas Furnance: Predicting phase (the Real Data(red) Vs Sim. result(blue))", type = "l", ylab = "CO2")

> lines(x2, result.test[, 2], col="blue", type = "l")

> par(op)
