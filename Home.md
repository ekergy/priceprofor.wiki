## Introducción.

Priceprofor es un proyecto de observación y explotación de datos del [Mercado Ibérico de Electricidad](https://es.wikipedia.org/wiki/Mercado_eléctrico_de_España).

El proceso de funcionamiento del mercado esta dividido en varios mercados (que componen el Mercado Mayorista) hasta la formación de precios. Cada uno de ellos con su operador y con funcionamiento y objetivos bien definidos. Puede consultar más detalles de los mercados y operadores/agentes envueltos en el Mercado Mayorista en la página de [Energia y Sociedad](http://www.energiaysociedad.es/ficha/el-mercado-mayorista).

Cada unos de los mercados es controlado por un operador que puede ser el [Operador de Sistema o el Operador de Mercado](https://es.wikipedia.org/wiki/Agentes_del_mercado_espa%C3%B1ol_de_energ%C3%ADa_el%C3%A9ctrica#Operador_del_Mercado_y_Operador_del_Sistema). El funcionamiento de los mercados sigue un orden bien definido hasta la [formación de precios](http://www.energiaysociedad.es/documentos/5_1_formacion_de_precios_en_el_mercado_mayorista_diario_de_electricidad.html).


El Mercado Minorista es donde entran las comercializadoras y los tomadores de contratos eléctricos (clientes-consumidores).

> **_Para el tema de comercializadoras y consumidores, ahorro y eficiencia tenemos smecoop, smedashboard y el sme opendata project_**

## Etapas del Proyecto:

1. Identificar [fuentes de datos](/ekergy/priceprofor/wiki/Fuentes%20de%20datos) disponibles con los resultados de los mercado y otros datos de interés.
   
2. Análisis del Precio del Mercado Diario de Electricidad como serie Histórica [Alisado Exponencial HWTES](/ekergy/priceprofor/wiki/HWTES%20Holt-Winters%20Triple%20Exponential%20Smoothing) . Y en este enlace se explica como se ha utilizado el metodo 
[HWTES aplicado al mercado](/ekergy/priceprofor/wiki/HWTES%20Mercado%20Diario%20Electrico)

3. Análisis del Precio del Mercado Diario de Electricidad como serie Histórica [Redes Neuronales ARNN](/ekergy/priceprofor/wiki/ARNN%20Auto%20Regressive%20Neural%20Network) El codigo del paquete ARNN para R esta disponible en la seccion de descargas. Y en este enlace se explica como se ha utilizado el metodo 
[ARNN aplicado al mercado](/ekergy/priceprofor/wiki/ARNN%20Mercado%20Diario%20Electrico)

4. Base de datos de las tecnologías involucradas en el precio de casación [Tecnologías y Precios]

5. Análisis del Resultado del Mercado Diarios teniendo en cuenta Previsiones y las tecnologías involucradas en el precio [Universidad]

6. Base de datos de los agentes de mercado [Productores y Compradores]

7. Análisis de cada agente de mercado y sus ofertas [¿?¿?¿?¿?];

8. Métodos de Previsión y Predicción del precio del Mercado Diario  [¿?¿?¿?¿?¿?¿?¿]

9. Estratégias de Compra y venta a seguir y informes de resultados  [¿?¿?¿?¿?¿?¿?¿]

10. Mercados de Futuros y contratación Bilateral [¿?¿?¿?¿?¿?¿?¿]

## Sistema de información de **Priceprofor**

Los subtotales de energía (o tecnologías) que intervienen en el mercado eléctrico, están disponibles en OMIE con 3 dias de retraso y también actualizados día a día en REE pero con la diferencia de que en REE se necesita de cálculos para obtener los mismos valores

 * http://www.omie.es/aplicaciones/datosftp/datosftp.jsp?path=/pdbc_stota/
 * http://www.esios.ree.es/web-publica/

Por tanto, se deben usar para los últimos 3 días respecto a la fecha actual, los datos que hay en REE, y sustituirlos por los mismos datos de OMIE cuando esten disponibles


El sistema de información de Priceprofor abarca tareas como:

 * Actualización automática de la información de los mercados;
 * Actualización automática de otras fuentes de información de interés para el sector;
 * Gestión de los datos;
 * Estadísticas y otras consultas de los resultados. Explotación visual de los datos;
 * Automatización de informes y de Predicciones y Previsiones del Precio de la Electricidad.
 * etc **otras o futuras tareas del sistema de información**

El sistema de información de Priceprofor esta dividido en varias componentes.

### Componentes del sistema de información priceprofor:

#### [omieinfosys]:

Información disponibilizada por el **Operador de Mercado**. Procesamos la información en energía producida por tecnologías y precio del mercado diario, que además fija los valores del precio para los futuros negociados en otros mercados financieros.
Tiene un carácter financiero aunque contiene, en su proceso de casacion de precios, restrinciones "a priori" del Operador de Sistema.

Más información y especificaciones en [omieinfosys].

#### [reeinfosys]:
Información disponibilizada por el **Operador de Sistema**. Tiene un caracter fisico-Ingenieril. La información se disponibiliza de forma agregada, ya que para el operador de sistema es necesario saber todas las unidades que están produciendo energía independientemente del mercado donde esa unidad la ha negociado.
Esta página, además, disponibiliza alguna información que podemos considerar de *input* para el mercado:
 * Las previsiones de Demanda Horaria
 * y de la generación eólica.

Más información y especificaciones en [reeinfosys].

#### [unidadesinfosys]:
La Información disponibilizada para las unidades de producción no esta centralizada. Aquí pretendemos gestionar dos tipos de información distinta: Unidades de producción y las ofertas que realizan. Hay que rellenar la información con varias fuentes.

Más información y especificaciones en [unidadesinfosys].

#### [mibelcalendarsys]
Diferenciación entre día laborable y festivo (Calendario y laboralidad en el Mibel). Esta componente aún no ha sido desarrollada ya que solamente hemos realizado estudios con la parte Española del mercado. Pero es interesante referenciar dicha componente ya que podrá ser muy util en trabajos futuros.

#### [hidrometeosys]
Datos Hidrologicos y Meteorologicos: Información de Temperatura, reservas Hidráulicas. Esta componente aún no ha sido desarrollada. Hace falta conseguir fuentes para esta información y realizar estudios para saber de como integrarla con los resultados del Mercado Diario.

#### [priceproforsys]:
La Información de esta componente depende de los sistemas definidos anteriormente.
La idea es uniformizar lo máximo de información y centralizarla para realizar los estudios necesarios y realizar previsiones y predicciones para el Mercado de Electricidad. Esta componente es el punto de partida para los estudios realizados.

#### [modellingsys]:
Esta componente permite realizar estudios comparativos entre los modelos y los metodos predictivos que se incorporan en el proyecto. La idea es poder realizar comparativas y incluso combinaciones de los metodos estudiados. Además de realizar un back-testing a los modelos por forma que distintos modelos sean comparables y obtener un sistema de predicciones consistente y coherente para el Mercado Diario de Electricidad.

Más información y especificaciones en [modellingsys].

### Disponibilizar los datos manejados con formato OPEN-Data:
Ya tenemos metodología y los datos se pueden descargar fácilmente con la aplicación o usando directamente nuestra base de datos Mongodb. No falta crear la pagina y los procesos automatizados para que esta información este accesible dentro del formato Standard de Open-Data definido por la unión europea: http://open-data.europa.eu/en/data/

> Propuesta de trabajo: Todos aquello que estén interesados en colaborar contacte con <Hugo Marr​ão>(hmarrao@ekergy.es).

## Modelos Predictivos con el sistema de información de **Priceprofor**

### ARIMA Modelados [Universidad]:

Se ha realizado un estudio usando técnicas ARIMA y similares. [en breve disponibilizaremos los papers realizados].

### HTWS:

Se ha estudiado el Método Académico de [HWTES Holt-Winters Triple Exponential Smoothing](HWTES Holt-Winters Triple Exponential Smoothing).

Se ha aplicado [este modelado](HWTES Mercado Diario Electrico) a los precios del mercado (con una vision de serie Temporal) para obtener un método predictivo. Este modelo está en backtesting.

> Propuesta de trabajo: Aplicar el método de [HWTES Holt-Winters Triple Exponential Smoothing](HWTES Holt-Winters Triple Exponential Smoothing) con las variables de Mercado de Tecnologías Demanda y otras que se puedan considerar importantes.


### ARNN (redes neuronales)

Se ha estudiado el Método Académico de [ARNN Auto Regressive Neural Network](ARNN Auto Regressive Neural Network).

Se ha aplicado [este modelado](ARNN Mercado Diario Electrico) a los precios del mercado (con una vision de serie Temporal) para obtener un método predictivo. Este modelo está en backtesting.

> Propuesta de trabajo: Aplicar el método de [ARNN Mercado Diario Electrico](ARNN Mercado Diario Electrico) con las variables de Mercado de Tecnologías Demanda y otras que se puedan considerar importantes.

### Modelo de los Vecinos:
Este problema solo esta en formulación pero la idea para este método es construir una métrica que nos permita comparar días similares y construir previsiones de mercado usando combinaciones lineales de dichos días.

> Propuesta de trabajo: Ekergy tiene mucho interés en construir este modelo para una formulación del problema contacte con <Hugo Marr​ão>(hmarrao@ekergy.es).

### Modelo de Lógica difusa:
Este problema solo esta en formulación pero la idea para este método es construir reglas difusas coherentes con el funcionamiento del mercado para definir funciones de base para el modelado y cálculo de previsiones del Mercado Diario.

> Propuesta de trabajo: Ekergy tiene mucho interés en construir este modelo para una formulación del problema contate con <Hugo Marr​ão>(hmarrao@ekergy.es).

### Algoritmo Genético y optimización:
Este problema solo está en formulación pero la idea esta relacionada con el modelo de Logica difusa. La evolucion de cada función base de precio para las tecnologías en el Mercado Diario, son distintas para hora. Con esta analise se pretende establecer una métrica que permita entender esta evolución en el Mercado al largo del historico.

> Propuesta de trabajo: Ekergy tiene mucho interés en construir este modelo para una formulación del problema contacte con <Hugo Marr​ão>(hmarrao@ekergy.es).

### Sistema de Analytics para el mercado:
Pretendemos adicionar cálculos de Business Analytics (ej: agregado de volumen en dinero ...) para realizar estudios y informes con lo datos del mercado. La idea aqui es definir un modelo para los datos de priceprofor dentro del formato [OLAP](http://en.wikipedia.org/wiki/Online_analytical_processing).

> Propuesta de trabajo: Ekergy está trabajando en este sistema. Todos aquello que estén interesados en colaborar contacte con <Hugo Marr​ão>(hmarrao@ekergy.es).

   
# Priceprofor2:

Una vez concluido el sistema de información de priceprofor, la creación de priceprofor2 es un paso natural para la área de las finanzas.
Aquí la idea es procesar los resultados de los mercados de materia prima que usa la energía, sus contrataciones en Bolsa y la posible relación entre estrategias de las unidades productivas y los valores en bolsa de sus empresas matrices.

# Estudio: Generación verde es posible¿?

Usando el sistema de información de priceprofor pretendemos verificar si de verdad las companias "verdes" estan haciendo lo que dicen hacer. El objetivo aqui no es regular la actividad de las comercializadoras (Las comercializadoras obtienen sus certificados) sino más bien conocer las estrategias que las comercializadoras siguen y exponer de una forma empirica lo que es ser 100% verde.
También poder evaluar los efectos en el mercado por si una gran parte de los consumidores tuviera un contrato de este tipo (100%).
Este estudio tiene la posibilidad de usar heramientas como el el smedashboard y smecoop.

----------------------------------------------------------------------------------------------------------------
[omieinfosys]:https://github.com/ekergy/priceprofor/wiki/omieinfosys
[reeinfosys]:https://github.com/ekergy/priceprofor/wiki/reeinfosys
[reninfosys]:https://github.com/ekergy/priceprofor/wiki/reninfosys
[unidadesinfosys]:https://github.com/ekergy/priceprofor/wiki/unidadesinfosys
[mibelcalendarsys]:https://github.com/ekergy/priceprofor/wiki/mibelcalendarsys
[hidrometeosys]:https://github.com/ekergy/priceprofor/wiki/hidrometeosys
[priceproforsys]:https://github.com/ekergy/priceprofor/wiki/priceproforsys
[modellingsys]:https://github.com/ekergy/priceprofor/wiki/modellingsys
[proyectos]:https://github.com/ekergy/priceprofor/wiki/proyectos