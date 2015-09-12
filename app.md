### Login and Register door

> App es el objeto de php que facilita el ingreso y registro del usuario a el sitio web, dividiendo nuestro sitio en dos secciones:

1. Proceso de admición
2. [Seccion inciada]()

` <div id="registrar"></div>`

` <div id="login"></div>  <?`
`  
     

     //name file: index.php 
     include('db_user.php');
     include('funcionPhp.php');
     include('app.php');

     $a = new app();//Proceso de admición

     $a->putFormRegis("#resgistrar","index.php");//Registrar
     $a->putFormlog("#login","index.php");//Ingresar

     if($a->loging()=="true")
     {
      echo "Hola " . $a->email();
      //Está en Sección
     }
     ?>
`




