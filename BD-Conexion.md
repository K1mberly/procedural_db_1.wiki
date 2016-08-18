**PHP necesario**  
![](https://cloud.githubusercontent.com/assets/17814110/17758747/a23f3a94-64b7-11e6-8ae9-887b3babbf23.PNG)   
 
En la linea 2 se define la constante DB_USER con el valor de root  
En la linea 3 se define la constante DB_PASSWORD con el valor de nyqazx  
En la linea 4 se define la constante DB_HOST con el valor de localhost  
En la linea 5 se define la constante DB_NAME con el valor de test3  
En la linea 7 $dbc= @mysqli_connect(DB_HOST, DB_USER, DB_PASSWORD, DB_NAME), la funcion mysqli_connect crea/abre una nueva conexion al servidor y lo guarda en dbc  
En la linea 8 mysqli_connect_error() devuelve la descripcion del ultimo error, que en este caso seria Could not connect to MySQLCould not connect to MySQL.  

 
