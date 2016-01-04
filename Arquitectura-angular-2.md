# Arquitectura de angular 2.

En la siguiente figura podemos observar de forma genérica como vamos a pintar una pantalla:

![Arquitectura de angular 2](https://raw.githubusercontent.com/blancoparis-tfc/angular2-tfc/master/blob/img/Arquitectura.jpg)

Como podemos ver en el diagrama anterior, en angular 2 para pintar cada una de pantallas nos apoyaremos en los siguientes componentes generales:

* Componente: Es la clase  que controla un trozo de la pantalla. Digamos que es la que engancha todo desde la plantilla donde vamos a indicar cómo maquetar la pantalla hasta los diferentes servicios que vamo a utilizar.
* Plantilla: Es la que representa la región que vamos a pintar en pantalla.
* Servicios: Es el servicios que acceder al servidor para recuperar,  los datos, guardarlos y enviarlos.

A continuación vamos a detallar, los diferentes de tipos de componentes que nos ofrece angular 2:

## Modulo
Las aplicación de angular 2, son modulares, para lo cual utilizaremos el mecanismo que se ha creado en el estandar [ES2015](https://babeljs.io/docs/learn-es2015/), para módulos de la nueva especificación de javascript. 

> _**Defininción**_: Un modulo en general es un bloque coherente de código dedicado a un solo proposito .

En angular tenemos diferentes tipos de modulos:
* _**Componentes**_: Es un modulo donde definiremos los componentes siguiente la siguiente sintaxis <nombre>.component.ts.
* _**Servicios**_: Es donde definiremos los servicios de nuestra aplicación.
* _**Biblioteca**_: Es un modulo que agrupa varias modulos privados, en los que nos hace de fachada. Ejemplo angular/core. Asi es como esta agrupado todo el framework de angular2.
* **_Variables_**: Es donde guardaremos las variables o constantes. Lo usuaremos para parametrizar nuestra aplicación o crear constantes, enumerados ...
* _**Funciones**_: Es donde guardaremos las funciones de utilizades que necesitemos sobre nuestro desarrollo.

Ahora que ya hemos visto que es un modulo y algunos de los diferentes tipos de modulos que vamos a tener en una aplicación de java script, vamos a ver como organizar una aplicación estandar en angular 2.

1. _**boot.ts**_:Este es el modulo que va inicializar la aplicación, configurar el sistema de enrutamiento y injectar todos los modulos que nos interesen que vea la aplicación.
```javascript
import 'rxjs/operator/map';
import 'rxjs/operator/mergeMap';
import 'rxjs/observable/interval';

import {bootstrap} from 'angular2/platform/browser';
import {ROUTER_PROVIDERS, LocationStrategy, HashLocationStrategy} from 'angular2/router';
import {provide} from 'angular2/core';
import {HTTP_PROVIDERS} from 'angular2/http';
import {AppComponent} from './app.component';
import {MenuService} from './services/menu/menu.service';
import {AsientoService} from './services/contabilidad/asiento/asiento.service';
import {DbpDialogo} from './core/modal/dialogo';

bootstrap(AppComponent,[
    ROUTER_PROVIDERS // Provedor de enrutamiento
    ,HTTP_PROVIDERS // Provedor del recurso http
    ,MenuService,AsientoService
    ,DbpDialogo
    ,provide(LocationStrategy, {useClass: HashLocationStrategy})
  ]);
```
> Es el boot que hemos utilizado para nuestra aplicación, aqui le indicamos como tiene que funcionar el enrutador, y le injectamos los difernetes servicios que vamos a utilizar.
2. _**app.component.ts**_:Es el componente base de toda la aplicación, el primero que se carga y desde el que vamos a definir el esqueleto de la aplicación.
```javascript
import {Component} from 'angular2/core';
import {ROUTER_PROVIDERS,RouterOutlet,RouteConfig} from 'angular2/router';
import {Inicio} from './components/inicio/inicio.component';
import {About} from './components/about/about.component';
import {Contacto} from './components/contacto/contacto.component';
import {CabeceraComponent} from './components/comun/cabecera.component';
import {PieComponent} from './components/comun/pie.component';
import {AsientoComponent} from './components/contabilidad/asientos/asiento.component';
import {ModalComponent} from './components/ejemplos/modal/modal.component';
@RouteConfig([
  {path: '/Inicio',   component: Inicio,    as: 'Inicio'},
  {path: '/About',    component: About,     as: 'About'},
  {path: '/Contacto', component: Contacto,  as: 'Contacto'},
  {path: '/Asiento',  component:AsientoComponent, as:'Asiento'},
  {path: '/ModalEjemplo', component: ModalComponent, as:'ModalEjemplo'}
])
@Component({
    selector: 'my-app',
    templateUrl: '/src/app/app.component.html',
    directives:[CabeceraComponent,RouterOutlet,PieComponent]
})
export class AppComponent {}
```
> Es es el esqueleto de nuestra aplicación, como podemos ver por un lado tenemos la configuración del enrutador, y por otro el esqueleto de la aplicación con la cabecera, contenedor y pie.

> Hemos explicado primero que son y como funcionan los modulos en javascript, por que aunque no es algo que nos proporciona el framework de angular 2, es una nueva carateristica de javascript 6, que vamos a utilizar tanto para poder organizar el proyecto, como crear las diferentes partes.

## Componente

Un componente es una clase que controla un trozo de la pantalla a la que llamaremos vista. En angular todas las partes de la pantalla estan controladas por componentes.

En angular, se crean, actualizar y destruyen componentes. Los cuales tienen un ciclo de vida en el que el programador puede actuar si es necesario.

A continuación vamos a ver un ejemplo de componente.
```javascript
@Component({
    selector: 'my-app',
    templateUrl: 'Hola caracola',
   
})
export class AppComponent {}
```
> Este componente de ejemplo es muy simple, solo escrime en la region de pantalla que controla '**_Hola caracola_**'

## Plantilla

La plantilla, digamos que representa la región de pantalla que representa a un controlador. Haciendo un simil al mundo de java, se parece a un JSP (salvando las distancias). 

Las plantillas en angular tiene una sintaxis, con la que tendremos condicionales,  bucles, bindeos y el controlador angular es capaz de pintar la region de pantalla correspondiente. Ojo en la plantilla indicaremos los bindeos que pueden ser uniderecionales o bidirecionales, de cada componente.

Por ejemplo podemos bindear una propiedad en la plantilla a un atributo de la clase que representa el controlador, si el controlador cambia el valor  se cambiara en la plantilla. O otro caso distinto puede ser bindear un evento como el de click en la plantilla y asociarlo a una operación de la clase, cuando se ejecute el evento se ejetura la operación.

## Metadatos

Los metadatos, son los que le dicen a angular como procesar una clase.

Como ejemplo vamos a ver como se define un componente. 
```javascript
    @Component({
      selector:    'tfc-selector',
      templateUrl: 'app/tfc.component.html',
      directives:  [TfcDbpComponent],
      providers:   [TfcService]
    })
    export class HeroesComponent { ... }
```
* **selector**:Es un selecto css, donde pondremos el componente.
* **tempalteUrl**Es la dirección de la plantilla, del controlador.
* **directives**:Es un array con los componentes y diferentes directivas que requiere la plantilla.
* **providers**: Es un array con los proveedores de inyeción de dependencias.

> La plantilla, los metadatos y el componente describen la vista.

## Enlaces (Binding)

Angular 2, nos proporciona, el mecanismo para actualizar los datos de manera automatica y enlazar los eventos a acciones del controlador... 

> De esta manera por un lado nos quitamos de realizar esta tediosa tarea manualmente (Nos ahorramos tiempo de desarrollo, como facilita el mantenimiento) y lo que es mas importante evitamos errores.

En angular los bindeos afectaran a:
* _**Datos**_:Que es el modelo que vamos a a presentar en la plantilla y cuando se cambia un dato que cambie en la pantalla.
* _**Eventos**_: Son las acciones que se lanzan desde la pantalla, que propagamos al controlador.

Una vez que sabemos, que vamos a enlazar, vamos a ver las direciones, ya que angular 2 ahora en la forma de declararlo nos indica que direccion va a ser el enlace:
* **[**_<---_**]**: Esto indica que la accion empieza en el componente a la plantilla (pantalla). Ejemplo vamos aactualizar un dato.
```javascript
[elemento]="elementoSeleccionado"  // Llama a la función de elemento seleccionado y carga en el elemento.
```

```javascript
{{elemento.nombre}} // Pinta el atributo nombre del modelo elemento.
```
> Este ultimo ejemplo, hace uso de la interpolación (se parece al EL de jsp), para realizar el bindeo y es el unico caso en el que no queda representando en la sintaxis la dirección.

* **(**_--->_**)**: Esto indica que la acción empieza en el pantalla y llega al controlador.
```html
 <div (click)="selecionarDato(dato)"></div>
```

> Al realizar un click sobre la reguion que representa el div, se llamara al método de selecionarDato(dato). En este caso la accion la proboca un evento de pantalla.

* **[(**_<---->_**)]**:Esto indica que la acción empieza en la pantalla y llega al controlador y viceversa.

```html
   <input [(ngModel)]="modelo.nombre"/>
```

> En este ejemplo lo que hacemos es enlazar la propiedad modelo.nombre, esto quiero decir que si el controlador cambia la propiedad se cambia en la pantalla y si el cambio se realizar en la pantalla, re repercute en el modelo que tenemos en el controlador.

> En la documentación de angular lo resumen muy bien esto en el siguiente figura.
![Binding](https://angular.io/resources/images/devguide/architecture/databinding.png)

## Directivas:

Las directivas de angular 2 son  dinamicas. Las directivas son las encargadas de dar las indicaciones en la plantilla, para transformar el arbol dom.

> Los componentes, tambien son una directiva, pero debido a su importancia en el framework, se le decidio dar mas peso.

Aparte de los componentes, tenemos dos tipos de directivas:
* _**Atributo**_: Se llama asi por que aparecen dentro de una etiqueta como si fuera un atributo. Se pueden usar para alterar la apariencia, el comportamiento, enlazar datos.

```javascript
 <input [(ngModel)]="modelo.nombre">
```

> En este ejemplo enlazamos un datos.

* **estructurales**: Alteran el diseño añadiendo, quitando o sustiyend elemento en el dom. 
```javascript
<div *ngFor="elemento of elementos"></div>
<tfc-detalles *ngIf="elementoSelecionado"></tfc-detalles>
```
> 1. *ngFor: Pintar tantos div como elementos tengamos.
> 2. *ngIf: Si existe el elemento seleccionado se pinta el tfc-detalles.

## Servicios:

Un servicio es una clase que debe hacer algo especifico y hacerlo bien.

Las aplicaciones de angular 2, seran grandes consumidoras de servicios y digamos que depende del desarrollador los diferentes tipos de servicios que vamos a tener, a continuación vamos a ver algunos:
* Puede ser de tipo BackEnd: En este caso sera una fachada que que enganchara, con el servidor por ejemplo, tendremos un servicio por cada entidad. (Pueden ir emparejados con los del servidor y llamarse igual si puede ser para facilitar el mantenimiento).
* Puede ser utilidades: Como por ejemplo podemos crear una utilidades para centralizar los logs, que ahora por ejemplo usamos la consola, pero si mañana aparece un framework estilo logback(en java), solo tenemos que cambiar el código de la utilidad.
* Pueden ser configuraciones: Cualquier tipo de configuración, el idioma, el formato de fecha, (lo que necesitemos ...)

* Cualquier cosa que necesitemos. 
 ## Inyeción de dependencias:

Es una manera de proporcionar nuevas instancias de una clase con las dependencias totalmente formadas que requiere.

> La mayoria de las dependencias seran servicios.

En angular 2, la inyección de dependencias va a utilizar dos mecanismos, con diferentes responsabilidades:
* _**Inyector **_(injector):Es el encargado de crear la instancia, si no existe (utilizara al proveedor que tenga registrado), y manteneral en el contexto. Si existe una instanacia la devuelve.

* _**Provedor **_(provider): Es el que sabe como crear la instancia del la clase que vamos a inyectar.

Es muy importante saber donde definamos la inyeción de dependencias, por ejemplo:
1. Si lo hacemos en el bootstraap, sera la misma instancia para toda la aplicación.
2. Si lo hacemos en un componente, cada vez que se cree ese componente se crear una nueva instancia.

> Esto que parece tribial es importante, ya que nos indicara en que contexto la clase se comportara como un singleton etc...

## Herramientas de angular 2.

Ahora vamos a ver otros tipos de herramientas que nos proporciona angular y una breve descripción.

### Animaciones
Angular 2 nos proporciona una biblioteta de animicaciones, que nos abstraera de la css.

### Bootstrap

Se encarga de arrancar angular y establecer las configuraciones.

Se encarga de arrancar angular y establecer las configuraciones. 

En angular 2 el index.html no se procesa para evitar choques con el servidor y por razones de seguridad, esto nos permitirá usar en el servidor en el index {{}}

1. El bootstrap lo tenemos que invocar con el componente de aplicación y se realizarán las siguientes acciones.
Buscar en el árbol DOM, el selector del componente de aplicación, que es la region de pantalla que va a controlar angular 2. 
2. Se crear un nuevo injector (desde el de la plataforma). Opcionalmente puede anular el comportamiento por defecto de  la configuración, ivocan en el bootstrap el componentInjectableBindings .
3. Se crea una zona de angular y la conecta a la instancia de detección de cambios de angular.
4. Crear un DOM emulado en la sombra, en la raiz del elemento relacionado y se carga la plantilla.
5. Se crea una instancia del componente especificado.
6. Por último asociado la detección de cambios a los proveedores de datos.  

La zona en angular 2, es la región de pantalla donde se verán afectados los cambios entre la pantalla y el modelo. (para más información revisar en el api ngZone).

En este apartado vamos a inyectar los servicios comunes y las posibles configuraciones.
```javascript
@Component({selector: 'my-app', template: 'Hello {{ name }}!'})
class MyApp {
 name: string = 'World';
}

function main() {
 return bootstrap(MyApp);
}

```
A continuación vamos a ver un ejemplo, de como cambiar el enrutador de angular 2 para que ponga en las rutas parciales la #. Inyectando la clase que va a establecer la estrategia del location.

```javascript
@Component({selector: 'my-app', template: 'Hello {{ name }}!'})
class MyApp {
 name: string = 'World';
}

function main() {
 return bootstrap(MyApp,provide(LocationStrategy, {useClass: HashLocationStrategy}));
}
```

> El orden de poner el router_providres y con la estrategia importa ya que el router providers establecer una por defecto y el segundo la remplaza la estrategia por defecto.

### Deteción de cambios

Angular 2 nos proporcionara ciertos mecanismos, para controlar la deteción de cambios, pararlos... Lo cual nos permitira por ejemplo si necesitamos mejorar los tiempos por que tenemos muchos tiempos decidir cuando se hace la detección de los cambios.

### Enrutador (Router)

Es una herramienta que nos permite navegar en una aplicación multipantalla.

Es una herramienta que nos permite navegar en una aplicación multipantalla.

Una URL en la barra del navegador y entramos en una pantalla, este es el modelo que sigue el router de angular.

Para trabajar con el router de angular tenemos que tener en cuenta 3 cosas:
* El mapeo de la ruta a un componente @RouterConfig.
* El mecanismos para indicarle la ruta [routerLink]. O cambiando la url en el navegador.
* Indicarle donde vamos a pintar el componente, <router-outlet>
  
**@RouterConfig**

Usaremos este decorador, para mapear una ruta a un componente, se apoya en la clase RouteDefinition. Por cada mapeo vamos a configurar las siguientes propiedades:
* _**path**_: Es la ruta a la que vamos a asociarlo.
* _**name**_: Es el nombre de la ruta, la cual tiene que estar escrita en PascalCase
* _**component**_: Es el componente que vamos a utilizar

```javascript
@RouterConfig([
 {path:’/asiento’, name:’Asiento’, component:AsientoComponent},
 {path:’/inicio’, name:’Inicio’, component:InicioComponent}
])
```
**routerLink**

Es la directiva de atributo (que vamos a vincular a una etiqueta a), que vamos a utilizar, para indicarle que mapeo tiene que seguir, se guiará por el atributo name. 
```html
<a [routerLink]=”[‘Asiento’]”> asiento </a>
```

**router-outlet**

Es simplemente la etiqueta donde vamos a cargar el componente 
```javascript
<router-outlet></router-outlet>
```

### Eventos

Al igual que en el DOM se utilizan los eventos, el mecanismo de comunicarse entre diferentes servicios y componentes usaremos los objetos observables de RxJs

### Formularios

Angular 2 nos ofrece ciertas herramientas para trabajar con los formularios, para trabajar con diferentes escenarios de entrada de datos, validaciones etc...

### Http

Es la herramienta que utilizaremos en angular 2 para comunicarnos con el servidor, nos permite obtener, modificar, guardar o eliminar los datos.

### Enganches al ciclo de vida

Los componentes de angular tienen un ciclo de vida, al cual el programador se puede enganchar si lo necesitamos.

### Tuberias (pipes):

Son servicios para transformar los valores de la pantalla.