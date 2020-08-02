# Tutorial 
### Introducción  
como parte de nuestro proyecto se nos asigno la tarea de analizar una base de datos, se nos asigno una base de datos(Datos_ENEMDU_PEA_v2.csv) para su análisis se nos dio a elegir utilizar databrick o zeppelin como herramientas,nuestro grupo eligió zeppelin el cual funciona en el sistema operativo Ubuntu Linux, la instalación de los addons en Ubuntu es diferente a utilizar windows, con esto en mente empecemos con el tutorial. 

Para empezar con esta herramienta necesitamos Java:

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part0.jpg)

La instalación debe ser en una terminal del mismo sistema

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part1.png)

Empezamos la instalación con:  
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

### Spark

Ya instalado la base de java procedemos a instalar la spark una solución Big Data orientada al procesamiento de datos.
Se descarga desde sus pagina web [Apache Spark](https://zeppelin.apache.org/download.html)

`Click derecho en la carpeta donde descargaste el Spark y abrir terminal`

`tar -xvf spark-2.4.6-bin-hadoop2.7.tgz`

`sudo mv spark-2.4.6-bin-hadoop2.7 /usr/local/ `

`sudo ln -s /usr/local/spark-2.4.6-bin-hadoop2.7/ /usr/local/spark `

`cd /usr/local/spark`

`export SPARK_HOME=/usr/local/spark`

`$SPARK_HOME/sbin/start-master.sh`

`$SPARK_HOME/sbin/start-slave.sh spark://ethane:7077`

`$SPARK_HOME/sbin/stop-slave.sh`

`$SPARK_HOME/sbin/stop-master.sh`