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