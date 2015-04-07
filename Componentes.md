### Componentes del sistema de información:

Tenemos varios sistemas de información de donde extraemos los datos del mercado eléctrico, dado que existen varias fuentes distintas, que pretendemos unificar, para tener una información mas completa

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

#### [reninfosys]:
Componente relativa a la gestión y explotación de los datos liberados por el Operador de Sistema Portugués. COMPONENTE POR DESARROLLAR para los interesados ver proyectos o contactar responsable del repositorio.

#### [priceproforsys]:
La Información de esta componente depende de los sistemas definidos anteriormente.
La idea es uniformizar lo máximo de información y centralizarla para realizar los estudios necesarios y realizar previsiones y predicciones para el Mercado de Electricidad. Esta componente es el punto de partida para los estudios realizados.

#### [modellingsys]:
Esta componente permite realizar estudios comparativos entre los modelos y los metodos predictivos que se incorporan en el proyecto. La idea es poder realizar comparativas y incluso combinaciones de los metodos estudiados. Además de realizar un back-testing a los modelos por forma que distintos modelos sean comparables y obtener un sistema de predicciones consistente y coherente para el Mercado Diario de Electricidad.

Más información y especificaciones en [modellingsys].

#### [mibelcalendarsys]
Diferenciación entre día laborable y festivo (Calendario y laboralidad en el Mibel). Esta componente aún no ha sido desarrollada ya que solamente hemos realizado estudios con la parte Española del mercado. Pero es interesante referenciar dicha componente ya que podrá ser muy util en trabajos futuros.

#### [hidrometeosys]
Datos Hidrologicos y Meteorologicos: Información de Temperatura, reservas Hidráulicas. Esta componente aún no ha sido desarrollada. Hace falta conseguir fuentes para esta información y realizar estudios para saber de como integrarla con los resultados del Mercado Diario.

-----------------------------------------------------------------------------------
[omieinfosys]:https://github.com/ekergy/priceprofor/wiki/omieinfosys
[reeinfosys]:https://github.com/ekergy/priceprofor/wiki/reeinfosys
[reninfosys]:https://github.com/ekergy/priceprofor/wiki/reninfosys
[unidadesinfosys]:https://github.com/ekergy/priceprofor/wiki/unidadesinfosys
[mibelcalendarsys]:https://github.com/ekergy/priceprofor/wiki/mibelcalendarsys
[hidrometeosys]:https://github.com/ekergy/priceprofor/wiki/hidrometeosys
[priceproforsys]:https://github.com/ekergy/priceprofor/wiki/priceproforsys
[modellingsys]:https://github.com/ekergy/priceprofor/wiki/modellingsys
[proyectos]:https://github.com/ekergy/priceprofor/wiki/proyectos