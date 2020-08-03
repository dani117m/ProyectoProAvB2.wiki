### La primera parte tenemos los resultados (preguntas) y para la segunda parte, como se genero el resultado(codigos)
## Pregunta 1 
Encontrar la cantidad total de géneros por cada etnia en la base de datos.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/tema2pregunta1.png)

## Pregunta 2 
Edad promedio de personas en cada rama de actividad.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/tema2pregunta2.png)
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/tema2pregunta2.1.png)

## Pregunta 3
Cantidad promedio de ingreso por etnia 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/tem2pregunta3.png)

## Pregunta 4 
Cantidad máxima de ingreso por etnia 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/tema2pregunta4.png)

## Pregunta 5
Cantidad mínima de ingreso por etnia

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/tema2pregunta5.png)

## Pregunta 6
Visualización de edad promedio por rama de actividad de los ciudadanos.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/6.png)

## Pregunta 7
Con este metodo(z.show) vemos de forma mas visual el ingresos promedio por etnia.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/7.png)

## Pregunta 8
Cantidad de personas por etnia por cada año

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/8.png)

## Pregunta 9
Visualización de edad promedio por grupo de ocupaciones de los ciudadanos.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/9.png)

## Pregunta 10
Ingresos por meses de cada etnia

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/preguntasAnalisisT2/10.png)

Código utilizado:

Encontrar la cantidad total de géneros por cada etnia en la base de datos

In [1]:
`val crosGeneroEtn = data.stat.crosstab("etnia", "genero").orderBy("etnia_genero")`

`crosGeneroEtn.show`

Edad promedio de personas en cada rama de actividad.

In [2]:
`data.groupBy("rama_actividad").pivot("genero").avg("edad").orderBy("rama_actividad").show`

Este método esta mas refinado y mejora su presentación la usuario.

In [3]:
`data.groupBy("rama_actividad").pivot("genero").agg(round(avg("edad")).cast(IntegerType)).orderBy("rama_actividad").show`

Cantidad promedio de ingreso por etnia 

In [4]:
`data.groupBy("etnia").pivot("genero").avg("ingreso_laboral").orderBy("etnia").show`

Cantidad máxima de ingreso por etnia 

In [5]:
`data.groupBy("etnia").pivot("genero").max("ingreso_laboral").orderBy("etnia").show`

Cantidad mínima de ingreso por etnia 

In [6]:
`data.groupBy("etnia").pivot("genero").min("ingreso_laboral").orderBy("etnia").show`

Visualizacion de edad promedio por rama de actividad de los ciudadanos.

In [7]:
`z.show(data.groupBy("rama_actividad").pivot("genero").agg(round(avg("edad")).cast(IntegerType)).orderBy("rama_actividad"))`

Con este metodo(z.show) vemos de forma mas visual el ingresos promedio por etnia.

In [8]:
`z.show(data.groupBy("etnia").pivot("genero").avg("ingreso_laboral").orderBy("etnia"))`

Cantidad de personas por etnia por cada año

In [9]:
`z.show(data.groupBy("etnia").pivot("anio").count.orderBy("etnia"))`

Visualizacion de edad promedio por grupo de ocupaciones de los ciudadanos.

In [10]:
`z.show(data.groupBy("grupo_ocupacion").pivot("genero").agg(round(avg("edad")).cast(IntegerType)).orderBy("grupo_ocupacion"))`

Ingresos por meses de cada etnia

In [11]:
`z.show(data.groupBy("mes").pivot("etnia").avg("ingreso_laboral").orderBy("mes"))`

