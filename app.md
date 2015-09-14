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
![](https://lh4.googleusercontent.com/vX__A65sAMerzkT-lzV7oDwwk7KcJoYH9SRsNAR9myrkyYSJJ7nVWPLEJpjsNYPQJrYTX_fy9vGBErQ=w1349-h685)

> App toma los datos de la base de datos [App-User del codigo sql](https://github.com/barjuegocreador93/focusPHP/blob/master/data_base/Apps-User_User.sql) Usando mysql con php en [db_user.php](https://github.com/barjuegocreador93/focusPHP/blob/master/APP/db_user.php)

> La class app hereda los metodos de functionPhp, lo cual facilita crear elementos de html o js con las variables de php y hablar un solo lenguaje.

