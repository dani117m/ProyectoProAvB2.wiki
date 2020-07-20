![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/Spark.png)
## Apache Spark
### ¿Que es apache Spark?
Apache Spark es un sistema de computación que se basa en Hadoop Map Reduce y que, principalmente, permite dividir o paralelizar el trabajo, ya que normalmente se instala en un clúster de máquina. La idea es que tengamos n máquinas, por ejemplo diez máquinas, y cada una de esas instancias va a tener instalada una versión de Apache Spark.
En la situacion que tengamos una gran cantidad de datos, podemos dividir el mismo en diez partes y cada parte se encargara una decima parte del fichero, y finalmente unirlos. Con esto hacemos el trabajo en menos tiempo ya que la velocidad es importante en el mundo de la Big Data.
### Características
Está integrado con Apache Hadoop.
Trabaja en memoria, con lo que se consigue mucha mayor velocidad de procesamiento.
Nos proporciona API para Java, Scala, Python y R.
Permite el procesamiento en tiempo real, con un módulo llamado Spark Streaming, que combinado con Spark SQL nos va a permitir el procesamiento en tiempo real de los datos. Conforme vayamos inyectando los datos podemos ir transformándolos y volcándolos a un resultado final.
### ¿Cuales son las funciones?
Respecto a su propósito general, la virtud de Spark es estar diseñado para cubrir una amplia gama de cargas de trabajo que previamente requerían sistemas distribuidos diferentes.

Éstos sistemas incluyen procesamiento batch, algoritmos iterativos, queries interactivas, procesamiento streaming… a menudo empleados todos ellos en un pipeline típico de análisis de datos.

Por último, hemos dicho que Spark es flexible en su utilización, y es que ofrece una serie de APIs que permiten a usuarios con diferentes backgrounds poder utilizarlo. Incluye APIs de Python, Java, Scala, SQL y R, con funciones integradas y en general una performance razonablemente buena en todas ellas.

Permite trabajar con datos más o menos estructurados (RDDs, dataframes, datasets) dependiendo de las necesidades y preferencias del usuario.

Además, como hemos ido viendo a lo largo del post, se integra de manera muy cómoda con otras herramientas Big Data, en especial aquellas procedentes del proyecto Apache.

Qué es Apache Spark (2018, Julio 02).
Recuperado de https://openwebinars.net/blog/que-es-apache-spark/

Apache Spark: Introducción, qué es y cómo funciona (2018, Enero).
Recuperado de https://www.esic.edu/rethink/tecnologia/apache-spark-introduccion-que-es-y-como-funciona

