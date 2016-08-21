**Proceso**
```php
     require_once('../mysqli_connect_1.php');
     if(empty($_GET['id'])){
        header('Location: tinymce_list.php');
     }
     $deleteArray=explode(",",$_GET['id']);
     $k=0;
     for ($i=0; $i < sizeof($deleteArray); $i++) {
  	if (sizeof($deleteArray) >0) {
        $sql= "DELETE FROM "."`tinymce`"." ";
        $sql.= "WHERE `id`=". $deleteArray[$i];
        $sql.= " LIMIT 1";        
        if($dbc->query($sql)){
           printf("%d fila modificada.\n", $dbc->affected_rows);
        }
  	    $k++;
          echo "<br>";
          echo "paso: "."<br>";
          echo $sql."<br>";
          echo $deleteArray[$i]."<br>";
  	  }else{
             echo "No se seleciono ningun checkbox: sizeof($deleteArray) <=0";
  	  }
     }
     header('Location: tinymce_list.php');
```   
En la linea 1 se conecta a la base de datos incluyendo el archivo mysqli_connect.php
En la linea 2 si la variable id esta vacia no hace nada y regresa al archivo tinymce_list.php  
En la linea 5 se forma un vector con los elementos de id que esten separados por una coma, el vector se guarda en la variable $deleteArray.  
En la linea 6 se inicializa la varisble k y se le da el valor de 0.  
En la linea 8 si el tamaño de la variable $deleteArray es mayor a cero entonces en la linea 9, 10 y 11  las consultas sql a ejecutar se asigna en la variable sql.  
* LIMIT:limit arroja el primer resultado con la condicion de los anterior, limita el numero de columnas del resultado.  

En la linea 12 sobre la conexion abierta dbc se hace la consulta query tomando en cuenta el codigo $sql. 
