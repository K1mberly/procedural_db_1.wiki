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
