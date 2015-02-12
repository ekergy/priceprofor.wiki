# Proyectos

Estos son los proyectos que tenemos incubando para mejorar y llevar priceprofor a una versión beta.
Los proyectos abarcan una amplia variedad de temas y de tecnologias. Desde investigación con los datos disponibles, integración de otras fuentes de datos o el desarrollo y explotación visual de la información.
Siendo un proyecto opensource la tecnologia a usar será opensource. Cualquier colaboración es bienvenida.

--------------------------
## Proyectos realizados

* Recoga automatizada y diaria de la información del mercado diario.
* Backend(CLI y API) para consulta de la información del mercado diario.
* Disponibilización la documentacion del Backend en readthedocs.org.
* Modelado y Previsiones con la técnica del Alisado Exponencial Triple para series Temporales.
* Modelado y Previsiones con la técnica del ARNN para series Temporales.
* Visualización de los precios y Tecnologias del Mercado Diario. (Aplicacion Mobil)

#### ARIMA Modelados [Universidad]:

Se ha realizado un estudio usando técnicas ARIMA y similares. [en breve disponibilizaremos los papers realizados].

#### HTWS:

Se ha estudiado el Método Académico de [HWTES Holt-Winters Triple Exponential Smoothing](HWTES Holt-Winters Triple Exponential Smoothing).

Se ha aplicado [este modelado](HWTES Mercado Diario Electrico) a los precios del mercado (con una vision de serie Temporal) para obtener un método predictivo. Este modelo está en backtesting.

> Propuesta de trabajo: Aplicar el método de [HWTES Holt-Winters Triple Exponential Smoothing](HWTES Holt-Winters Triple Exponential Smoothing) con las variables de Mercado de Tecnologías Demanda y otras que se puedan considerar importantes.

#### ARNN (redes neuronales)

Se ha estudiado el Método Académico de [ARNN Auto Regressive Neural Network](ARNN Auto Regressive Neural Network).

Se ha aplicado [este modelado](ARNN Mercado Diario Electrico) a los precios del mercado (con una vision de serie Temporal) para obtener un método predictivo. Este modelo está en backtesting.

> Propuesta de trabajo: Aplicar el método de [ARNN Mercado Diario Electrico](ARNN Mercado Diario Electrico) con las variables de Mercado de Tecnologías Demanda y otras que se puedan considerar importantes.

## Proyectos en Incubadora

-----------------------------------
### Explotación visual de los datos:
Las componentes de omieinfosys, reeinfosys priceproforsys y modellingsys estan desarrollados con un CLI y API y permiten consultar información aggregada y desglosada. Estos proyectos estan más orientados al desarrollo sobre estas APIs y CLIs. Eis un listado de algunos que ya tenemos en incudora


#### Mapa de calor de los precios horarios del Mercado Diario
* Mapa de calor del volumen en energia y precio de los resultado horarios
* Mapa de calor del volumen en energia y precio de los resultado aggregados por dia
* Mapa de calor del volumen en energia y precio de los resultado aggregados por semana
* Mapa de calor del volumen en energia y precio de los resultado aggregados por mes


#### Visualización del Mix de Energia en el Mercado Diario
Construción de Graficos de barras y de graficos de tartas.
* Visualizacion del Mix de Energia horario.
* Visualizacion del Mix de Energia aggregados por dia.
* Visualizacion del Mix de Energia aggregados por semana.
* Visualizacion del Mix de Energia aggregados por mes.

#### Sistema de Analytics para el mercado:
Pretendemos adicionar cálculos de Business Analytics (ej: agregado de volumen en dinero ...) para realizar estudios y informes con lo datos del mercado. La idea aqui es definir un modelo para los datos de priceprofor dentro del formato [OLAP](http://en.wikipedia.org/wiki/Online_analytical_processing).


### Integración de datos de las Unidades de producción:
> Este proyecto contiene una componente de investigación que ya esta en marcha pero aún falta madurar el conocimiento para que podamos integrar los datos de una forma coherente con los sistemas de información de priceprofor.
* El listado de unidades de producción esta disponible en la web de REE.
* Los datos de las unidades de producción son disponibilizados en 3 meses de retraso en la web de OMIE.
* La componente portuguesa del mercado disponibiliza dichos datos con 3 dias de retraso en la web de la REN.

* Descarga y actualizacion automatica de los datos disponibles.
* Desarrollo del Backend para una CLI y API de disponibilización de los datos.

---------------------------------------------------
### Explotación de técnicas de modelación/prevision:
Estudiar tecnicas académicas para la modelación y prevision de los resultados del mercado diario.
Ya tenemos 3 estudios realizados pero hasta ahora solamente se ha considerado el precio como una serie temporal. La realidad es distintas y buscamos integrar los datos de producción y demanda para modelar el precio. Con el modelo construido se procura realizar previsiones de los resultados del mercado.

#### Modelo de los Vecinos:
Este problema solo esta en formulación pero la idea para este método es construir una métrica que nos permita comparar días similares y construir previsiones de mercado usando combinaciones lineales de dichos días.

> Propuesta de trabajo: Ekergy tiene mucho interés en construir este modelo para una formulación del problema contacte con <Hugo Marr​ão>(hmarrao@ekergy.es).

#### Modelo de Lógica difusa:
Este problema solo esta en formulación pero la idea para este método es construir reglas difusas coherentes con el funcionamiento del mercado para definir funciones de base para el modelado y cálculo de previsiones del Mercado Diario.

> Propuesta de trabajo: Ekergy tiene mucho interés en construir este modelo para una formulación del problema contate con <Hugo Marr​ão>(hmarrao@ekergy.es).

#### Algoritmo Genético y optimización:
Este problema solo está en formulación pero la idea esta relacionada con el modelo de Logica difusa. La evolucion de cada función base de precio para las tecnologías en el Mercado Diario, son distintas para hora. Con esta analise se pretende establecer una métrica que permita entender esta evolución en el Mercado al largo del historico.

> Propuesta de trabajo: Ekergy tiene mucho interés en construir este modelo para una formulación del problema contacte con <Hugo Marr​ão>(hmarrao@ekergy.es).


----------------------
## Proyectos en Marcha

### Generador de combinaciones de mercado, mediante distribuiciones empiricas, usando la tecnica de los vecinos.
Este proyecto 

### Estudio de Conjuntos difusos aplicados a los resultados del Mercado Diario.

### Disponibilización de los datos de mercado agregados en FI-WARE CKAN.

### Disponibilización del software en el openstack de FI-WARE lab.

### Definición de los requisitos del proyecto priceprofor para fase beta.
* 

