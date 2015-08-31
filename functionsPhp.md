>_functionsPhp es una clase de PHP que te permite crear codigo HTML o JS con tus variables de PHP si tener que usar los tres lenguajes al tiempo!_

# 1. functionsPhp
  1. Constructor
  2. **mkjsPHP**
  2. **mkjqueryPHP**
  2. **mkjhtmlPHP**
  2. **createForm**
  2. **custom_form_login**
  2. **custom_form_login**

### mkjsPHP(#1,#2,#3) void

> _metodo que permite crear un script de javascript donde podras programar en tres partes:_

`echo <script>  _#1_  $(document).ready(function{ _#2_ }); _#3_  </script>`

### mkjqueryPHP($html,$method,$jquery) string

> _metodo que permite crear un modelo de jquery llamando a **$html** como el selector, **$metodo** el metodo que vas a usar (empty por defecto), y **$jquery**  el ultimo elemento:_

`$($html).$metodo($jquery);`

### mkjhtmlPHP($html,$attr,$text,$jp,$etiquets) string

> _metodo que permite crear un codigo html para javascript donde sus parametros **$html** es el nombre de la etiqueta, **$attr** son los atributos de la etiqueta enviados en un array associative ( **array("attr1"=>"val", "atr2"=>"val")** ), **$text** es el contenido de nuestra etiqueta html, $jp es el parametro para determinar si el primer elemento en la cocatenacion **"frist"** o si es el ultimo **"final"** y por ultimo es **$etiquets** que permite espesificar si nuestra etiqueta se cierra **(1)** y **(2)** si es abierta:_

si $etiquets == 2 entonces
`<$html $attr >$text</$html > `

si $etiquets == 1 entonces
`<$html $attr >`

### Ejemplo

`$a= new functionsPhp();`

`$i=$a->mkjhtmlPHP("h1", array("class"=>"miClase"), "Hola Mundo","frist",2);`

`$i.=$a->mkjhtmlPHP("input", array("type"=>"text", "name"=>"Nombre", "placeholder"=>"Nombre"),"final");`

`$i.=$a->mkjhtmlPHP("form", array("action"=>"mipagina.php","method"=>"post"),**$i**,"frist",2);`

`$i.=$a->mkjqueryPHP("body","append",$i);`

`$a->mkjsPHP(";",$i);`


El resultado es:

`    <body>

      <form action="mipagina.php" method="post">

         <h1>Hola Mundo</h1>

         <input type="text" name="nombre" placeholder="Nombre">  

      </form>

    </body>
`

### createForm($url,$html_putform,$html_inputs,$method) void

> _Crea forms rápidamente y de esta forma: **$url** es la direcion destino del form, **$html_putfrom** es elemento html donde estara ubicado el form,**$html_inputs** es un array pero cada posicion de él será un elemento html de esta forma: (**["html"="input","attr"=["type"=>"text","name"=>"name","value"=>"Nombre"]],["html"=>"a","text"=>"click aquí","href"=>"pagina3.html"]**) y por ultimo el **$method** que permite enviar el form como **post** o **get**._

### Ejemplo

`$a= new functionsPhp();`

`$a->createForm("mipagina.php","body",[["html"=>"h1", "text"=>"Hola Mundo"],["html"=>"input","attr"=>["type"=>"text","name"=>"Nombre", "placeholder"=>"Nombre"]]],"get");`

El resultado es:
`    <body>

      <form action="mipagina.php" method="post">

         <h1>Hola Mundo</h1>

         <input type="text" name="nombre" placeholder="Nombre">  

      </form>

    </body>

