**1. SQL necesario**  
![](https://cloud.githubusercontent.com/assets/17814110/17723792/64cf966e-6402-11e6-9893-fdea604ef524.PNG)  

Primero se conecta a la base de datos incluyendo el archivo mysqli_connect.php  
Se crea la variable query con la consulta sql correspondiente. Previamente esta consulta debera ser probada en phpMyAdmin  
Se realiza una consulta a la base de datos y la respuesta se guarda en la variable response en forma de una matriz  

**2. HTML necesario**  
![](https://cloud.githubusercontent.com/assets/17814110/17723941/ad470eb2-6403-11e6-9a9c-a864bd4e948e.PNG)  

Si se recibe una respuesta de la base de datos entonces el if de la linea 39 es TRUE y se ejecuta el while.  
El while se repetira mientras su condicion sea verdadera.  
La funcion mysqli_fetch_array($response) corta el primer vector de la matriz response, quedando esta con un vector menos. El vector cortado se le asigna a la variable row.  
Los tr son filas y los td son columnas mientras que id y text_area son indices del vector row (tambien se pueden representar  con 0 y 1).  
El else es en caso de que la base de datos no devuelva nada y manda un mensaje de error. La conexion se cierra en la linea 54 con la funcion mysqli_close($dbc).  

***
  
Manual PHP (Referencias):  

**1. [[require_once|http://php.net/manual/es/function.require-once.php]]**
![](https://cloud.githubusercontent.com/assets/17814110/17745245/bf79d282-6470-11e6-8efc-cf423f36c6cf.PNG)
  
**2. [[mysqli_query|http://php.net/manual/es/mysqli.query.php]]**  
![](https://cloud.githubusercontent.com/assets/17814110/17750925/70bea54a-648a-11e6-987a-5a6b4380f1a9.PNG)  
Se realiza la consulta del query a la base de datos  

**3. [[mysqli_fetch_array|http://php.net/manual/es/function.mysql-fetch-array.php]]**  
![](https://cloud.githubusercontent.com/assets/17814110/17753028/f58accfa-6493-11e6-8df0-42ff856b3254.PNG)
Corta el primer vector de una matriz, quedando esta con un vector menos. El vector cortado se le asigna a una variable nueva.  

**4. [[$_POST|http://php.net/manual/es/reserved.variables.post.php]]**  
![](https://cloud.githubusercontent.com/assets/17814110/17784361/dddd35da-6541-11e6-9a0f-0474b02baa79.PNG)  
El metodo post lo que hace es mandar lo que se escribio en los campos a la pagina indicada en el action del formulario.  

**5. [[$_GET|http://php.net/manual/es/reserved.variables.get.php]]**  

El metodo get manda la información a través de la url, la variable GET no requiere de un formulario que le mande informacion.  

**6. [[$_SESSION|http://php.net/manual/es/reserved.variables.session.php]]**  
La variable de sesion es un arreglo que va creciendo, sirve para guardar datos y usarlos en una pagina distinta. Para usarlo en un archivo al inicio del mismo se debe colocar session_start();  
 
**7. [[isset()|http://php.net/manual/es/function.isset.php]]**  
Determina si la variable esta definida (existe) y no es NULL.  
  
**8. [[Operadores logicos ( &&, or, ==, !=)|http://php.net/manual/es/language.operators.logical.php]]**  
![](https://cloud.githubusercontent.com/assets/17814110/17790884/24764772-655e-11e6-9fef-50579dd54d80.PNG)  

![](https://cloud.githubusercontent.com/assets/17814110/17791038/d878fe22-655e-11e6-901c-240167732fff.PNG)  

**9.[[Header('Location: xxxx')|http://php.net/manual/es/function.header.php]]**  
Sirve para redireccionar a otra pagina.  
   
**10. [[session_start()|http://php.net/manual/es/function.session-start.php]]**  
Inicia una sesion.  

**11. [[mysqli_close|http://php.net/manual/es/mysqli.close.php]]**  
Cierra una conexión previamente abierta a una base de datos.  
