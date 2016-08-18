**1. PHP necesario**  
![](https://cloud.githubusercontent.com/assets/17814110/17760870/71f0a268-64c8-11e6-9751-47a2abb50311.PNG)   
Inicia una sesion.  

![](https://cloud.githubusercontent.com/assets/17814110/17761057/a97bdd14-64c9-11e6-86e7-923c08fb8b03.PNG)  
En la linea 32 la condicion if (isset($_SESSION["aviso"])) verifica si existe la variable de sesion aviso,  no ocurre nada.  
Sino se crea una variable de sesion aviso vacia (34, 36). 
 
![](https://cloud.githubusercontent.com/assets/17814110/17761235/052e0154-64cb-11e6-9637-aa579a5c0498.PNG)  
En la linea 42 la condicion if ($_SESSION["aviso"] != "") verifica si la variable de sesion no esta vacia, entonces se  imprime con echo el contenido de la variable de sesion aviso.  
En la linea 44 la variable de sesion aviso se vacia.  

**2. HTML necesario**  
![](https://cloud.githubusercontent.com/assets/17814110/17761448/cff52efc-64cc-11e6-9414-f30b92c00e72.PNG)  
En el formulario cuando se presiona el boton submit se envia la informacion del textarea a tynimce_process.php mediante el metodo post.  

