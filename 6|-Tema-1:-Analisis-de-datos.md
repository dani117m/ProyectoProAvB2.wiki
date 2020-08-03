## Análisis de datos relacionado con etnias, ingresos, grupo de ocupaciones, ramas de actividades, genero


## Pregunta 1
### ¿Cual es la cantidad de personas por Etnia?

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/1.png)

Los mestizos son los que mas hay, como segundo los indígenas y le sigue los montubios.
***
Consulta simple de agrupación y conteo de etnias, la cantidad de personas por etnia. 

`data.groupBy("etnia")
.count()
.sort("etnia")
.show()`


## Pregunta 2
### ¿Porsentaje Indigenas, Afroecuatorianos , Negro y Mulato?

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/2.png)

Los indigenas componen un 12.12% al total de personas que se han encuestado y le sigue los Afroecuatorianos, los Negros y finalente los Mulatos.
***

## Pregunta 3

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/3.png)

Los afroecuatorianos es la etnia que recibe mayor ingresos.
***

## Pregunta 4

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/4.png)

La etnia de los Negros es el que que tiene el mayor porcentaje tiene que ganan menos del salario basico unificado.
***

## Pregunta 5

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/5.png)

Los afroecuatorianos tienen mayor porcentaje de tener mas del salario basico unificado.
***

## Pregunta 6

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/6.png)

Los Negros tienen un porcentaje mayor de tener el salario basico unificado
***

## Pregunta 7

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/7.png)

Los indigenas tienen un minimo de 0$ y maximo de 44234$
Los Afroecuatorianos tienen un minimo de 0$ y maximo de 13500$
Los Negro tienen un minimo de 0$ y maximo de 20100$
Los Mulato tienen un minimo de 0$ y maximo de 12900$
***

## Pregunta 8

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/8.png)

El grupo opcupacion que domina en las 4 etnias es Trabajadores no calificados, ocupaciones elementales
***

## Pregunta 9

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/9.png)

La actividad que domina en las 4 etnias es la Agricultura, ganadería caza y silvicultura y pesca

***

## Pregunta 10

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/10.png)

El genero que domina en las 4 etnias es el Hombre
***

## Pregunta 11

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/PreguntasAnalisis/11.png)

Los Indigenas con 4, seguido los Mulatos con 3 , los Afroecuatorianos con 2 y finalmente los Negros con 1 son las personas que ganan mas de 100000
***

### Código utilizado:

Se importa `import org.apache.spark.sql.types._` y se estructura la base de datos con su diferentes tipos de atributos.
 
In [0]:

 `import org.apache.spark.sql.types._
 val myDataSchema = StructType(
     Array(
         StructField("id_persona", DecimalType(26, 0), true), 
         StructField("anio", IntegerType, true), 
         StructField("mes", IntegerType, true), 
         StructField("provincia", IntegerType, true), 
         StructField("canton", IntegerType, true), 
         StructField("area", StringType, true), 
         StructField("genero", StringType, true), 
         StructField("edad", IntegerType, true), 
         StructField("estado_civil", StringType, true), 
         StructField("nivel_de_instruccion", StringType, true), 
         StructField("etnia", StringType, true), 
         StructField("ingreso_laboral", IntegerType, true), 
         StructField("condicion_actividad", StringType, true), 
         StructField("sectorizacion", StringType, true), 
         StructField("grupo_ocupacion", StringType, true), 
         StructField("rama_actividad", StringType, true), 
         StructField("factor_expansion", DoubleType, true)
     ));`

In [1]:

Importamos la base de datos de nuestro archivo csv de nuestro ordenador y lo subimos a zeppelin.

`val data = spark
  .read
  .schema(myDataSchema)
//  .option("inferSchema", true)
  .option("header", "true")
  .option("delimiter", "\t")
  .csv("/home/ricardoifc/Documentos/ProyectoProAv/datos_proyecto/Datos_ENEMDU_PEA_v2.csv");`

1¿Cual es la cantidad de personas por Etnia?
In [3]:

Consulta simple de agrupación y conteo de etnias, la cantidad de personas por etnia. 

`data.groupBy("etnia")
.count()
.sort("etnia")
.show()`

Con este método creamos una dataframe por etnia:

Etnia indígena 

In [4]:

`val dataI = data.where($"etnia" === "1 - Indígena")`
`print("\nIndigenas: " + dataI.count + "\n")`

Etnia Afroecuatoriano 

In [5]:

`val dataA = data.where($"etnia" === "2 - Afroecuatoriano")`
`print("\nAfroecuatoriano: " + dataA.count + "\n")`

Etnia Negro 

In [6]:

`val dataN = data.where($"etnia" === "3 - Negro")`
`print("\nNegro: " + dataN.count + "\n")`

Etnia Mulato
 
In [7]:

`val dataM = data.where($"etnia" === "4 - Mulato")`
`print("\nMulato: " + dataN.count + "\n")`



¿Porsentaje Indigenas, Afroecuatorianos , Negro y Mulato?

Se utiliza un print donde se puede calcular el porcentaje de los diferentes dataframes.

In [9]:

`print(f"\n${(dataI.count / data.count.toDouble) * 100}%.2f%% Indigenas \n${(dataA.count / data.count.toDouble) * 100}%.2f%% Afroecuatoriano \n${(dataN.count / data.count.toDouble) * 100}%.2f%% Negro \n${(dataM.count / data.count.toDouble) * 100}%.2f%% Mulato \n")`

¿Cual es el valor promedio de ingresos para Indigenas, Afroecuatorianos , Negro y Mulato?

Mostrar el valor promedio con `avg` con relación a los indígenas.

In [11]:

`dataI.select(avg("ingreso_laboral").as("Indigenas")).show`

Mostrar el valor promedio con `avg` con relación a los Afroecuatorianos.

In [12]:

`dataA.select(avg("ingreso_laboral").as("Afroecuatorianos")).show`

Mostrar el valor promedio con `avg` con relación a los Negro.

In [13]:

`dataN.select(avg("ingreso_laboral").as("Negro")).show`

Mostrar el valor promedio con `avg` con relación a los Mulato.

In [14]:

`dataM.select(avg("ingreso_laboral").as("Mulato")).show`

¿Cual es el porcentaje de Indigenas, Afroecuatorianos , Negro y Mulato que ganan menos del salario minimo unificado?

Con este método nos aseguramos que el porcentaje sea el correcto 

In [16]:

`var pMenorASBIndigena = (dataI.where($"ingreso_laboral" < 400).count / dataI.count.toDouble) * 100 `
`print("\nIndigenas: " + pMenorASBIndigena + "\n")`

In [17]:

`var pMenorASBAfroecuatoriano = (dataA.where($"ingreso_laboral" < 400).count / dataA.count.toDouble) * 100`
`print("\nAfroecuatorianos: " + pMenorASBAfroecuatoriano + "\n")`

In [18]:

`var pMenorASBNegro = (dataN.where($"ingreso_laboral" < 400).count / dataN.count.toDouble) * 100 `
`print("\nNegro: " + pMenorASBNegro + "\n")`

In [19]:

`var pMenorASBMulato = (dataM.where($"ingreso_laboral" < 400).count / dataM.count.toDouble) * 100 `
`print("\nMulato: " + pMenorASBMulato + "\n")`

¿Cual es el porcentaje de Indigenas, Afroecuatorianos , Negro y Mulato ganan mas del salario minimo unificado?

In [21]:

`var pMayorrASBI = (dataI.where($"ingreso_laboral" > 400).count / dataI.count.toDouble) * 100 `
`print("\nIndigenas: " + pMayorrASBI + "\n")`

In [22]:

`var pMayorASBA = (dataA.where($"ingreso_laboral" > 400).count / dataA.count.toDouble) * 100 `
`print("\nAfroecuatorianos: " + pMayorASBA + "\n")`

In [23]:

`var pMayorASBN = (dataN.where($"ingreso_laboral" > 400).count / dataN.count.toDouble) * 100 `
`print("\nNegro: " + pMayorASBN + "\n")`

In [24]:

var pMayorASBM = (dataM.where($"ingreso_laboral" > 400).count / dataM.count.toDouble) * 100 
print("\nMulato: " + pMayorASBM + "\n")

¿Cual es el porcentaje de Indígenas, Afroecuatorianos , Negro y Mulato que ganan el salario basico unificado?

In [26]:

`var pIgualASBI = (dataI.where($"ingreso_laboral" === 400).count / dataI.count.toDouble) * 100 `
`print("\nIndigenas: " + pIgualASBI + "\n")`

In [27]:

`var pIgualASBA = (dataA.where($"ingreso_laboral" === 400).count / dataA.count.toDouble) * 100 `
`print("\nAfroecuatorianos: " + pIgualASBA + "\n")`

In [28]:

var pIgualASBN = (dataN.where($"ingreso_laboral" === 400).count / dataN.count.toDouble) * 100 
print("\nNegro: " + pIgualASBN + "\n")

In [29]:

`var pIgualASBM = (dataM.where($"ingreso_laboral" === 400).count / dataM.count.toDouble) * 100 `
`print("\nMulato: " + pIgualASBM + "\n")`

¿Cuales son los valores maximo y minimo que reciben Indigenas, Afroecuatorianos , Negro y Mulato por sus actividades laborales?

In [31]:

`dataI.select(min("ingreso_laboral").as("Minimo Indigenas"), max("ingreso_laboral").as("Maximo Indigenas")).show`

In [32]:

`dataA.select(min("ingreso_laboral").as("Minimo Afroecuatorianos"), max("ingreso_laboral").as("Maximo Afroecuatorianos")).show`

In [33]:

`dataN.select(min("ingreso_laboral").as("Minimo Negro"), max("ingreso_laboral").as("Maximo Negro")).show`

In [34]:

`dataM.select(min("ingreso_laboral").as("Minimo Mulato"), max("ingreso_laboral").as("Maximo Mulato")).show`

¿Cuales son los grupos de ocupacion que realizan los Indigenas, Afroecuatorianos , Negro y Mulato?

In [36]:

`dataI.groupBy("etnia", "grupo_ocupacion").count().sort("grupo_ocupacion").show()`

In [37]:

`dataA.groupBy("etnia", "grupo_ocupacion").count().sort("grupo_ocupacion").show()`

In [38]:

`dataN.groupBy("etnia", "grupo_ocupacion").count().sort("grupo_ocupacion").show()`

In [39]:

`dataM.groupBy("etnia", "grupo_ocupacion").count().sort("grupo_ocupacion").show()`

¿Cuales son las ramas que ocupa los Indigenas, Afroecuatorianos , Negro y Mulato?

In [41]:

`dataI.groupBy("etnia", "rama_actividad").count().sort("rama_actividad").show()`

In [42]:

`dataA.groupBy("etnia", "rama_actividad").count().sort("rama_actividad").show()`

In [43]:

`dataN.groupBy("etnia", "rama_actividad").count().sort("rama_actividad").show()`

In [44]:

`dataM.groupBy("etnia", "rama_actividad").count().sort("rama_actividad").show()`

¿Cantidad de mujeres y hombre Indigenas, Afroecuatorianos , Negro y Mulato?

In [46]:

`dataI.groupBy("etnia", "genero").count().sort("genero").show()`

In [47]:

`dataA.groupBy("etnia", "genero").count().sort("genero").show()`

In [48]:

`dataN.groupBy("etnia", "genero").count().sort("genero").show()`

In [49]:

`dataM.groupBy("etnia", "genero").count().sort("genero").show()`

Indigenas, Afroecuatorianos , Negro y Mulato que ganan mayor o igual a 100000
In [51]:

`print("\nIndigenas mayor o igual a 10000 : " +dataI.where($"Ingreso_laboral" >= 10000).count)`

In [52]:

`print("\nAfroecuatorianos mayor o igual a 10000: " + dataA.where($"Ingreso_laboral" >= 10000).count)`

In [53]:

`print("\nNegro mayor o igual a 10000 : " +dataN.where($"Ingreso_laboral" >= 10000).count)`

In [54]:

`print("\nMulato mayor o igual a 10000 : " +dataM.where($"Ingreso_laboral" >= 10000).count)`
