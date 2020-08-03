### Los datos categóricos 

Se observan cuando una variable se mide en una escala que sólo incluye a los posibles encuestados en un número limitado de grupos. Por ejemplo, en una encuesta donde se recoge información sobre variables como el género, estado civil, afiliación política, etc.

En esta parte utilizamos sentencia mysql que se diferencia de spark por que con este lenguaje es mas orientadas a consultas, como ejemplo vamos a observar la siguiente consulta:

`select *
from practicum.persona;`  

La misma muestra todo los datos que tenemos en nuestra base de datos.

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part37.png)

Usando la siguiente consulta podemos ver gráficamente los tipos de etnia en un pastel:

`select etnia, count(etnia) AS "Total de personas"
from practicum.persona
group by etnia; `

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part38.png)

También podemos consultar la cantidad de por ejemplo indígenas en una localidad en especifico. 

`select p.provincia , p.etnia, v.nombreProvincia , count(v.nombreProvincia) AS total
from practicum.persona p, practicum.provincia v
where etnia = "Indigena"  AND v.nombreProvincia =  "EL ORO";`

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part39.png)

En mysql también se puede utilizar un cast para convertir un valor por ejemplo string a un entero.

`select etnia, CAST(avg(edad) AS UNSIGNED) AS "Edad promedio"
from practicum.persona
group by etnia; `

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part40.png)

Los pasteles también puede ser usado un count para ver la cantidad de mujeres y hombre de la base de datos.

`SELECT genero, count(*) as "Total"
FROM practicum.persona
GROUP BY genero;`

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part41.png)

Otro ejemplo de pasteles con mas atributos:

`select grupo_ocupacion, avg((ingreso_laboral))AS salario_Promedio
from practicum.persona
group by grupo_ocupacion`

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part42.png)

Se puede utilizar el `where` para encontrar un dato en especifico:

`select etnia, nivel_de_instruccion, count(nivel_de_instruccion) AS "Nivel educativo"
from practicum.persona
where etnia = "Indigena"
group by nivel_de_instruccion
order by nivel_de_instruccion desc;` 

![](https://github.com/dani117m/ProyectoProAvB2/blob/master/imagenes/tutorial1/part43.png)
