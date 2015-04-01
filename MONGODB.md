Los datos de precios y otras variables necesarias para modelar y predecir el precio, se guardan en bbdd de esta forma

**_id**: identificador unico del documento en mongodb

**baseset**: fechas utilizadas para el modelo

**previsiones**: precios predichos para cada hora del dia

**dayahead**: dia siguiente al ultimo dia de datos considerados

**errormodelo**: array de errores del modelo para cada hora

**model**:

**parametros**: varios parametros que definen el modelo

**type**: nombre del modelo, hwtes, arnn, etc

    {

    "_id" : ObjectId("54e1b8c7c78f0313032fb72d"),

    "baseset" : [ 
        ISODate("2014-12-23T00:00:00.000Z"), ISODate("2014-12-24T00:00:00.000Z"), ISODate("2014-12-25T00:00:00.000Z"), ISODate("2014-12-26T00:00:00.000Z"), 
        ISODate("2014-12-27T00:00:00.000Z"), ISODate("2014-12-28T00:00:00.000Z"), ISODate("2014-12-29T00:00:00.000Z"), ISODate("2014-12-30T00:00:00.000Z"), 
        ISODate("2014-12-31T00:00:00.000Z"), ISODate("2015-01-01T00:00:00.000Z"), ISODate("2015-01-02T00:00:00.000Z"), ISODate("2015-01-03T00:00:00.000Z"), 
        ISODate("2015-01-04T00:00:00.000Z"), ISODate("2015-01-05T00:00:00.000Z"), ISODate("2015-01-06T00:00:00.000Z"), ISODate("2015-01-07T00:00:00.000Z"), 
        ISODate("2015-01-08T00:00:00.000Z"), ISODate("2015-01-09T00:00:00.000Z"), ISODate("2015-01-10T00:00:00.000Z"), ISODate("2015-01-11T00:00:00.000Z"), 
        ISODate("2015-01-12T00:00:00.000Z"), ISODate("2015-01-13T00:00:00.000Z"), ISODate("2015-01-14T00:00:00.000Z"), ISODate("2015-01-15T00:00:00.000Z"), 
        ISODate("2015-01-16T00:00:00.000Z"), ISODate("2015-01-17T00:00:00.000Z"), ISODate("2015-01-18T00:00:00.000Z"), ISODate("2015-01-19T00:00:00.000Z"), 
        ISODate("2015-01-20T00:00:00.000Z"), ISODate("2015-01-21T00:00:00.000Z"), ISODate("2015-01-22T00:00:00.000Z"), ISODate("2015-01-23T00:00:00.000Z"), 
        ISODate("2015-01-24T00:00:00.000Z"), ISODate("2015-01-25T00:00:00.000Z"), ISODate("2015-01-26T00:00:00.000Z"), ISODate("2015-01-27T00:00:00.000Z"), 
        ISODate("2015-01-28T00:00:00.000Z"), ISODate("2015-01-29T00:00:00.000Z"), ISODate("2015-01-30T00:00:00.000Z"), ISODate("2015-01-31T00:00:00.000Z"), 
        ISODate("2015-02-01T00:00:00.000Z"), ISODate("2015-02-02T00:00:00.000Z"), ISODate("2015-02-03T00:00:00.000Z"), ISODate("2015-02-04T00:00:00.000Z"), 
        ISODate("2015-02-05T00:00:00.000Z"), ISODate("2015-02-06T00:00:00.000Z"), ISODate("2015-02-07T00:00:00.000Z"), ISODate("2015-02-08T00:00:00.000Z"), 
        ISODate("2015-02-09T00:00:00.000Z"), ISODate("2015-02-10T00:00:00.000Z"), ISODate("2015-02-11T00:00:00.000Z"), ISODate("2015-02-12T00:00:00.000Z"), 
        ISODate("2015-02-13T00:00:00.000Z"), ISODate("2015-02-14T00:00:00.000Z"), ISODate("2015-02-15T00:00:00.000Z"), ISODate("2015-02-16T00:00:00.000Z")
    ],

    "previsiones" : [ 50.01, 42.58, 41.56, 41.30, 41.81, 41.48, 44.58, 61.334, 64.57, 65.43, 72.41, 68.87,
                       64.34, 61.64, 62.32, 62.77, 61.07, 60.55, 57.51, 67.03, 63.30, 54.74, 56.92, 50.31, 
                       64.00, 48.15, 46.08, 45.71, 44.98, 42.94, 43.82, 57.70, 59.53, 60.24, 62.99, 59.48, 
                       53.64, 46.53, 42.95, 43.19, 41.19, 48.51, 47.82, 54.57, 49.35, 34.29, 36.22, 31.86 ],

    "dayahead" : ISODate("2015-02-17T00:00:00.000Z"),

    "errormodelo" : [ 61.21, 56.00, 56.41, 53.30, 53.08, 52.18, 54.58, 47.83, 38.54, 42.26, 43.26, 44.90, 
                       46.56, 56.59, 60.96, 56.23, 54.29, 44.79, 45.39, 43.78, 40.27, 37.23, 48.62, 58.69 ],

    "model" : {

        "parametros" : {

            "alpha" : 0.5853219717070897,

            "beta" : 0,

            "period" : 28,

            "gamma" : 0.1

        },

        "type" : "hwtes"
    }
    }
