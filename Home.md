 **D3** (**Documentos controlados por Datos** o **D3.js*) por sus siglas en Inglés (**Data-Driven Documents** or **D3.js**) es una biblioteca de JavaScript para visualizar datos utilizando estándares web. D3 te ayuda a dar vida a los datos usando SVG, Canvas y HTML. D3 combina poderosas técnicas de visualización e interacción con un enfoque basado en datos para la manipulación de DOM, que le brinda todas las capacidades de los navegadores modernos y la libertad de diseñar la interfaz visual correcta para sus datos.    

## Recursos

* [Introducción](https://d3js.org/#introduction)
* [Referencia API](/d3/d3/blob/master/API.md)
* [Release Notes](/d3/d3/blob/master/CHANGES.md)
* [Galeria](Gallery)
* [Ejemplos](http://bl.ocks.org/mbostock)
* [Tutoriales](Tutorials)
* [Complementos](Plugins)
* [d3.js en Stack Overflow](http://stackoverflow.com/questions/tagged/d3.js)
* [d3-js Grupo de Google Plus](http://groups.google.com/group/d3-js)
* [d3-js Canal de Slack](https://d3js.slack.com) ([Invite](https://d3-slackin.herokuapp.com/))
* [d3-js Chat en Gitter](https://gitter.im/d3/d3)
* d3-js Canal IRC `#d3.js` en [irc.freenode.net](https://irc.freenode.net)

### Traducciones (No oficiales)
* [English](/d3/d3/wiki)
* [Español](/19cah/d3/wiki)
* [한국어](/zziuni/d3/wiki)
* [日本語](/d3/d3/wiki/JP-Home)
* [中文手册](API--%E4%B8%AD%E6%96%87%E6%89%8B%E5%86%8C)
* [中文手册v4](https://github.com/xswei/d3js_doc)
* [简体中文](CN-Home)
* [繁體中文](TW-Home)
* [Русский](API-Reference-\(русскоязычная-версия\))
* [Türkçe](/ahmetkurnaz/d3/wiki)
* [Indonesian](/widiantonugroho/d3/wiki)
* [Português](/jeanbauer/d3/wiki)

## Instalando

Si usa NPM, `npm install d3`. De lo contrario, descargue la [Ultima versión](https://unpkg.com/d3/build/). El paquete liberado es compatible con entornos AMD, CommonJS y vanilla. Cree un [paquete personalizado utilizando Rollup](http://bl.ocks.org/mbostock/bb09af4c39c79cffcde4) o su paquete preferido. También puede cargar directamente desde [d3js.org](https://d3js.org):

```html
<script src="https://d3js.org/d3.v4.js"></script>
```

Para la versión minificada:

```html
<script src="https://d3js.org/d3.v4.min.js"></script>
```

También puede usar las micro bibliotecas de D3 independientes. Por ejemplo, [d3-selection](https://github.com/d3/d3-selection):

```html
<script src="https://d3js.org/d3-selection.v1.min.js"></script>
```

Si prefiere anclar a un lanzamiento específico, intente con [CDNJS](https://cdnjs.com/libraries/d3) o [unpkg](https://unpkg.com/d3/).

## Entornos compatibles

D3 es compatible con navegadores "modernos", lo que generalmente significa todo _excepto_ IE8 y versiones anteriores. D3 está probado contra Firefox, Chrome, Safari, Opera, IE9 +, Android y también iOS. Partes de D3 pueden funcionar en navegadores más antiguos, ya que la biblioteca central D3 tiene requisitos mínimos: JavaScript y la API [W3C DOM](http://www.w3.org/DOM/). D3 usa el [Selectors API](http://www.w3.org/TR/selectors-api/) Nivel 1, pero puede precargar [Sizzle](http://sizzlejs.com/) para compatibilidad. Necesitará un navegador moderno para usar [SVG](http://www.w3.org/TR/SVG/) y [CSS3 Transitions](http://www.w3.org/TR/css3-transitions/ ) D3 no es una capa de compatibilidad, por lo que si su navegador no admite estándares, no tiene suerte. ¡Lo sentimos!

D3 también se ejecuta en [Node](http://nodejs.org/) y [web workers](http://www.whatwg.org/specs/web-apps/current-work/multipage/workers.html). Para usar DOM en Node, debe proporcionar su propia implementación de DOM; Se recomienda [JSDOM](https://github.com/tmpvar/jsdom). Para evitar la definición de un 'documento' global, pase un elemento DOM a d3.select o una NodeList a d3.selectAll, así:

```js
var d3 = require("d3"),
    jsdom = require("jsdom");

var document = jsdom.jsdom(),
    svg = d3.select(document.body).append("svg");
```

Al usar D3 en un entorno que admite [Módulos ES](http://exploringjs.com/es6/ch_modules.html), puede importar el paquete D3 predeterminado como espacio de nombres:

```js
import * as d3 from "d3";
```

Si desea importar un módulo D3 que no está incluido en el paquete predeterminado, debe asignarle un espacio de nombres separado:

```js
import * as d3 from "d3";
import * as d3GeoProjection from "d3-geo-projection";
```

Por esta razón, el patrón preferido es importar símbolos de los [Módulos D3](https://github.com/d3) directamente, en lugar de usar el paquete predeterminado:

```js
import {select, selectAll} from "d3-selection";
import {geoPath} from "d3-geo";
import {geoPatterson} from "d3-geo-projection";
```

Si está utilizando un paquete, asegúrese de que su paquete esté configurado para consumir el punto de entrada `modules` en el paquete.json. Consulte la página web [Resolver `mainFields`](https://webpack.js.org/configuration/resolve/#resolve-mainfields), por ejemplo.

## Desarrollo local (Test local)

Los navegadores imponen estrictos permisos de seguridad para evitar que lea archivos del sistema de archivos local. Para desarrollar localmente, debe ejecutar un servidor web local en lugar de usar `file: // ....`. Se recomienda node [http-server](https://www.npmjs.com/package/http-server). Instalar:

`npm install -g http-server` o `sudo npm install --global http-server`

Para ejecutar:

```
http-server & 
```

Esto iniciará el servidor en <http://localhost:8080> del directorio donde este trabajando.
