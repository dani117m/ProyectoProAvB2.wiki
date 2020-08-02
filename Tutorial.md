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

Para comenzar con el análisis de los datos podemos empezar con un la importacion del paquete `org.apache.spark.sql.types._` una vez echo, para manipular los archivos de nuestra Base de datos de forma mas facil podemos usar la sigueinte linea de código 

`import org.apache.spark.sql.types._ `

`val myDataSchema = StructType( `

`    Array( `

                                   `        StructField("id_persona", DecimalType(26, 0), true), `

`        StructField("anio", IntegerType, true), `

`        StructField("mes", IntegerType, true), `

`        StructField("provincia", IntegerType, true), `
 
`        StructField("canton", IntegerType, true), ` 

`        StructField("area", StringType, true), ` 

`        StructField("genero", StringType, true), ` 

`        StructField("edad", IntegerType, true), ` 

`        StructField("estado_civil", StringType, true), `

`        StructField("nivel_de_instruccion", StringType, true), `

`        StructField("etnia", StringType, true), `

`        StructField("ingreso_laboral", IntegerType, true), `

`        StructField("condicion_actividad", StringType, true), `

`        StructField("sectorizacion", StringType, true), `

`        StructField("grupo_ocupacion", StringType, true), `

`        StructField("rama_actividad", StringType, true), `

`        StructField("factor_expansion", DoubleType, true) `

`    ));`   

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part13.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part14.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part15.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part16.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part17.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part18.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part19.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part20.png)

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/part21.png)

