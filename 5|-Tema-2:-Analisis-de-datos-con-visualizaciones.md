## Pregunta 1 
Encontrar la cantidad total de géneros por cada etnia en la base de datos.

## Pregunta 2 
Edad promedio de personas en cada rama de actividad.

## Pregunta 3
Cantidad promedio de ingreso por etnia 

## Pregunta 4 
Cantidad máxima de ingreso por etnia 

## Pregunta 5
Cantidad mínima de ingreso por etnia

`val crosGeneroEtn = data.stat.crosstab("etnia", "genero").orderBy("etnia_genero")`
`crosGeneroEtn.show`
`data.groupBy("rama_actividad").pivot("genero").avg("edad").orderBy("rama_actividad").show`
`data.groupBy("rama_actividad").pivot("genero").agg(round(avg("edad")).cast(IntegerType)).orderBy("rama_actividad").show`
`data.groupBy("etnia").pivot("genero").avg("ingreso_laboral").orderBy("etnia").show`
`data.groupBy("etnia").pivot("genero").max("ingreso_laboral").orderBy("etnia").show`
`data.groupBy("etnia").pivot("genero").min("ingreso_laboral").orderBy("etnia").show`