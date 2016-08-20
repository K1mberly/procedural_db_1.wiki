**1. HTML y PHP necesario**  
Con el siguiente codigo se crea el boton, se define el id como delete para que cumpla con las instrucciones del javascript delete.  

```<a href="javascript:void(0)" class="btn btn-info" role="button" id="delete">Delete</a>```  

El siguiente codigo se desarrolla en la cuerpo de la tabla
```if($response){
              $contador=1;
              while($row = mysqli_fetch_array($response)){
        ?>
        <tr>
            <td class="col-sm-1">
              <div class="form-group">
                      <input type="checkbox" name="myCheckbox" value="<?php echo $row['id'];?>">
                      <!--&nbsp; -->
                      <a href="view_register.php?id=<?php echo $row['id'];?>">
                          <?php echo $contador;
                          $contador++;
                          ?>
                      </a>
              </div>

            </td>
            <td><?php echo $row['text_area'];?></td>
        </tr>

        <?php
              }
          } else{
                    echo "Couldn't issue database query<br />";
                    echo mysqli_error($dbc);
                }
                // Close connection to the database
                mysqli_close($dbc);```  

botones  
el proceso  =  delete_register     

  

