# Tutorial 
### Introducción  
como parte de nuestro proyecto se nos asigno la tarea de analizar una base de datos, se nos asigno una base de datos(Datos_ENEMDU_PEA_v2.csv) para su análisis se nos dio a elegir utilizar databrick o zeppelin como herramientas,nuestro grupo eligió zeppelin el cual funciona en el sistema operativo Ubuntu Linux, la instalación de los addons en Ubuntu es diferente a utilizar windows, con esto en mente empecemos con el tutorial. 

Para empezar con esta herramienta necesitamos Java:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part0.jpg)

La instalación debe ser en una terminal del mismo sistema

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part1.png)

Empezamos la instalación(sudo para dar permiso de usuario) con:  
`sudo apt install openjdk-8-jre-headless `

Exportamos los archivos: 

`export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/`

Se imprime el java_home para asegurar que este instalado: 

`echo $JAVA_HOME `

Exportamos el Path:

`export PATH=$PATH:$JAVA_HOME/bin` 

Nos aseguramos de que el Path este correcto:

`echo $PATH `

Vemos la versión de java que tenemos:  

`java -version`

### Instalar Spark
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part9.png)
Ya instalado la base de java procedemos a instalar la spark una solución Big Data orientada al procesamiento de datos.
Se descarga desde su pagina web oficial [Apache Spark](https://zeppelin.apache.org/download.html) (se recomienda zeppelin-0.9.0-preview2-bin-all.tgz)
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part7.png)
Una vez extraído el archivo nos ubicamos en la carpeta donde abriremos una terminal en el cual digitamos lo siguiente:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part8.png)
utilizamos tar para manipular los archivos dentro de la carpeta descargada:


`tar -xvf spark-2.4.6-bin-hadoop2.7.tgz`

Damos permisos de usuario para empezar ademas de elegir el lugar de instalación:

`sudo mv spark-2.4.6-bin-hadoop2.7 /usr/local/ `

`sudo ln -s /usr/local/spark-2.4.6-bin-hadoop2.7/ /usr/local/spark `

Ubicamos con la ubicación con cd: 

`cd /usr/local/spark`

Exportamos los datos de Spark de la carpeta:

`export SPARK_HOME=/usr/local/spark`

Una vez la finalizada la exportación nos vamos al master de spark,
en el cual podremos iniciar el mismos con Start-master:

`$SPARK_HOME/sbin/start-master.sh`

`$SPARK_HOME/sbin/start-slave.sh spark://ethane:7077`

También para el procesos de ejecución del mismo:

`$SPARK_HOME/sbin/stop-slave.sh`

`$SPARK_HOME/sbin/stop-master.sh`

### Instalar Zeppelin

En la misma carpeta anteriormente utilizada de igual manera abriremos una terminal,
se manejan los datos con tar nuevamente.

`tar -xvf zeppelin-0.9.0-preview1-bin-all.tgz `

Se le da permisos de super usuario:
por motivos de didácticos yo uso el usuario de mi computador:

`sudo mv zeppelin-0.9.0-preview1-bin-all /home/usarname/Documentos/`

Este es el comando con mi usuario:

`sudo mv zeppelin-0.9.0-preview1-bin-all /home/daniel/Documentos/`

S usa esto para iniciar zeppelin:

`sudo ln -s /home/daniel/Documentos/zeppelin-0.9.0-preview1-bin-all /home/ricardoifc/Documentos/zeppelin`

Ahora para levantar la herramienta utilizamos los siguientes comando en cualquier terminal:
Start para levantar zeppelin: 
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part10.png)

`/home/daniel/Documentos/zeppelin/bin/zeppelin-daemon.sh start`

Reload para recargar la pagina por si ocurre algún error: 
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part11.png)

`/home/daniel/Documentos/zeppelin/bin/zeppelin-daemon.sh reload`

Stop para paralizar el zeppelin:
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part12.png)

`/home/daniel/Documentos/zeppelin/bin/zeppelin-daemon.sh stop`

## Manipulación de datos, comando y visualizaciones 

Para comenzar con el análisis de los datos podemos empezar con un la importación del paquete `org.apache.spark.sql.types._` una vez echo, para manipular los archivos de nuestra Base de datos de forma mas fácil podemos usar la siguiente linea de código, en la cual usamos un `StructType`y `StructField` con el cual crearemos un dataframe, también se debe colocar el tipo de variable que es cada atributo ya sean String, decimal, int, double, etc... 

Estructuramos el dataframe:
![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part13.png)

Ahora procedemos a ingresar los datos de nuestro archivo CSV desde nuestro ordenador hasta el Zeppelin, el código `option("delimiter", "\t")` se utiliza para identificar el tipo de separador que tiene nuestra base de datos, este puede ser tanto saltos de linea como (;), (:), entre otros, como ejemplo de un delimitador diferente `option("delimiter", ";")`. 

Importación de datos:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part14.png)

Una vez importado la base de zeppelin podemos empezar con las consultas y el análisis de los datos, como primera consulta usamos un `data.groupBy.count().sort().show(), obteniendo la cantidad total de personas por etnia`.  

Ejemplo de consulta:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part15.png)

En zeppelin podemos crear dataframe que contenga solo una variable para evaluar, siendo esta una copia de la original pero que solo contiene los datos que deseamos:  

Método para crear un dataframe auxiliar: `val nombrenuevo = data.where($"nombrecolumna" === "valor de columna")`

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part16.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part17.png)

Con los dataframe creados podemos utilizarlos para sacar el procentaje de cada uno, esto se logra con la siguiente consulta.

`print(f"\n${(dataI.count / data.count.toDouble) * 100}%.2f%% Indigenas \n${(dataA.count / data.count.toDouble) * 100}%.2f%% Afroecuatoriano \n${(dataN.count / data.count.toDouble) * 100}%.2f%% Negro \n${(dataM.count / data.count.toDouble) * 100}%.2f%% Mulato \n")`

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part18.png)

También se utiliza `avg` para obtener el promedio, por ejemplo de un ingreso salarial o una edad:

Ejemplo 1 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part19.png)

Ejemplo 2

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part20.png)

Tambien podemos ver quien ganan menos del salario minimo unificado de esta forma:

Ejemplo 1

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part21.png)

Ejemplo 2

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part22.png)

De la misma manera podemos obtener quien gana mas del salario minimo unificado: 

Ejemplo 1

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part23.png)

Ejemplo 2

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part24.png)

Utilizando `min` para obtener el minimo ingreso salarial y `max` para obtener el maximo ingreso salarial: 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part28.png)

Los grupos de ocupacion tambien puede ser viualizados con este tipode codigos

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part29.png)

y Rama de actividades:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part30.png) 

Podemos agrupar y diferenciar entre dos tipos, en este ejemplo separamos entre hombre y mujer de la etnia Indigena.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part31.png)

Con `crosstab` podemos crear una tabla doble y ordenado.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part32.png)

Utilizando `pivot` esta sentencia ayuda a ver una tabla dinamica, `round` para redondear un atributo double, `cast` para convertir un atributo double a int.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part33.png)

### Visualizar 

Mediante `z.show` podemos visualizar de manera mas fácil los datos de nuestro análisis.

De esta manera se ve nuestra consulta con `z.show`:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part34.png) 

podemos modificar la forma en la que se ve la tabla: 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part35.png)

otro dejemplo decon `z.show` utilizando el ingreso laboral promedio 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part36.png) 

