# Proyectos

Estos son los proyectos que tenemos incubando para mejorar y llevar priceprofor a una versión beta.
Los proyectos abarcan una amplia variedad de temas y de tecnologias. Desde investigación con los datos disponibles, integración de otras fuentes de datos o el desarrollo y explotación visual de la información.
Siendo un proyecto opensource la tecnologia a usar será opensource. Cualquier colaboración es bienvenida.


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

----------------------
## Proyectos en Marcha

### Generador de combinaciones de mercado, mediante distribuiciones empiricas, usando la tecnica de los vecinos.
Este proyecto 

### Estudio de Conjuntos difusos aplicados a los resultados del Mercado Diario.

### Disponibilización de los datos de mercado agregados en FI-WARE CKAN.

### Disponibilización del software en el openstack de FI-WARE lab.

### Definición de los requisitos del proyecto priceprofor para fase beta.
* 

--------------------------
## Proyectos ya realizados

* Recoga automatizada y diaria de la información del mercado diario.
* Backend(CLI y API) para consulta de la información del mercado diario.
* Disponibilización la documentacion del Backend en readthedocs.org.
* Modelado y Previsiones con la técnica del Alisado Exponencial Triple para series Temporales.
* Modelado y Previsiones con la técnica del ARNN para series Temporales.
* Visualización de los precios y Tecnologias del Mercado Diario. (Aplicacion Mobil)

