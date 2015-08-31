>_functionsPhp es una clase de PHP que te permite crear codigo HTML o JS con tus variables de PHP si tener que usar los tres lenguajes al tiempo!_

1. functionsPhp
  1. Constructor
  2. **mkjsPHP**
  2. **mkjqueryPHP**
  2. **mkjhtmlPHP**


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


