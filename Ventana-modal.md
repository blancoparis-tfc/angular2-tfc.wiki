Vamos a diseñar un componente modal, en angular 2, que se apolle en bootstrap para pintar las ventanas modales.

# Uso
Vamos a ver como podemos usar la ventana modal, para lo cual vamos a ver como podemos llamar al modulo de las ventanas modales.
```javascript
import 
{
DbpDialogo, 
DbpDialogoAlertConf,
DbpDialogoConfirmarConf,
DbpDialogoBaseConf,
DbpDialogoRef
} 
from '../../../core/modal/dialogo';
```
Hemos creado 3 tipos de ventanas modales:

* **[Alert](https://github.com/blancoparis-tfc/angular2-tfc/wiki/Ventana-modal#alert)**: Nos muesta un mensaje, al usuario.
* **[Confirmar](https://github.com/blancoparis-tfc/angular2-tfc/wiki/Ventana-modal#confirmar)**: Nos muestra una ventana modal de confirmar.
* **[Componente](https://github.com/blancoparis-tfc/angular2-tfc/wiki/Ventana-modal#componente)**: Nos pinta en la ventana modal, un componente de angular.

> Estas operaciones, se encuentran en la clase (_**DbpDialogo**_), sera nuestra api.

## Alert:

Esta ventana modal, nos mostrara un mensaje.

La configuración de la ventana modal, usaremos el objeto (DbpDialogoAlertConf), que contiene los siguientes atributos:

* **titulo:**  Es el titulo que vamos a poner en la ventana modal.
* **mensaje:**  Es el mensaje que vamos a mostrar.

Para crear una ventana modal de tipo alert, llamaremos a la siguiente funcion en la clase _**DbpDialogo**_

```javascript
  public alert(elemento:ElementRef,dialogoConf:DbpDialogoAlertConf)
    :Promise<DbpDialogoRef>
```

**Parametros**
* **_elemento:ElementRef_**: Le pasamos el componente que va invocar la ventana modal. (Se puede injectar en el constructor del componente).
* **_dialogoConf:DbpDialogoAlertConf_**: Le pasamos la configuración, para los alert.

A continuación vamos a ver ejemplo de uso, en el cual se pintara una ventana modal, con el titulo '_ejemplo alert_' y el texto '_Esto es un ejemplo de ventana modal_'.

```javascript
import 
{
DbpDialogo, 
DbpDialogoAlertConf,
DbpDialogoRef
} 
from '../../../core/modal/dialogo';
...
constructor(private elemento:ElementRef,private dialogo:DbpDialogo){
}

  abrirAlert(){
    this.dialogo.alert(this.elemento,
       new DbpDialogoAlertConf(
               'Esto es un ejemplo de ventana modal',
               'ejemplo alert'))
       .then(dialogoRef=>{
            dialogoRef.cuandoCerramos
              .then((_)=>{
                   console.info('Se ha cerrado el alert')
              });
      return dialogoRef;
    });
  }
```
> El método nos devuelve una promesa que se ejecutara cuando se ha creado, ademas en este ejemplo nos vamos a enganchar, a la promesa de cierra, para que se ejecute un código cuando se cierra.

## Confirmar

Nos mostrara un mensaje, y nos permite realizar la operación de confirmar o cancelar.

Para la configuración de la ventana modal, usaremos el objeto (**_DbpDialogoConfirmarConf_**), que contiene los siguientes atributos:

* **titulo:**  Es el titulo que vamos a poner en la ventana modal.
* **mensaje:**  Es el mensaje que vamos a mostrar.
* **botonOk:**  El texto que pondremos en el boton ok, por defecto pondra el texto 'Ok'
* **botonCancelar:** El texto que pondremos en el boton de cancelar, por defecto pondra el texto 'Cancelar'

Para crear una ventana modal de tipo confirmar, llamaremos a la siguiente función en la clase _DbpDialogo_

```javascript
  public confirmar(elemento:ElementRef,dialogoConf:DbpDialogoConfirmarConf)
:Promise<ComponentRef>{

```

**Parámetros**
* **_elemento:ElementRef_**: Le pasamos el componente que va invocar la ventana modal. (Se puede injectar en el constructor del componente).
* **_dialogoConf:DbpDialogoConfirmarConf_**: Le pasamos la configuración, para la confirmación.

A continuación vamos a ver un ejemplo de uso, en la cual se pintara una ventana modal, para confirmar una operación, y tendremos dos promesas asociadas a la operación, para saber cuando le damos a ok o a cancelar:

```javascript
import 
{
DbpDialogo, 
DbpDialogoConfirmarConf,
DbpDialogoRef
} 
from '../../../core/modal/dialogo';
...
constructor(private elemento:ElementRef,private dialogo:DbpDialogo){
}

  abrirConfirmar(){
        this.dialogo.confirmar(this.elemento
        ,new DbpDialogoConfirmarConf(
                  'Mensaje de confirmar'
                 ,'Ejemplo de confirmar'))
           .then(dialogoComponent=>{
                 dialogoComponent.instance.cuandoOk
                    .then((_)=>{
                      console.info(' despues Ok 234');
                     });
                 dialogoComponent.instance.cuandoCancelar
                    .then((_)=>{
                       console.info(' despues cancelar 234');
                     });
    });
  } 

```
> La promesa cuandoOk, se ejecutara su clausura, cuando pulsemos el boton ok. La promea cuandoCancelar, se ejecutara su clausura cuando pulsemos el boton cancelar.

## Componente

En este ventana modal podemos inyectar un componente de angular 2. (Admite la posibilidad, de poder injectarle cosas al contexto del componente y nos podemos recuperar el componente al cerrar la ventana). Este tipo de ventana modal nos permite personalizala como nos de la gana.

Para la configuración de la ventana modal, usaremos el objeto (**_DbpDialogoBaseConf_**).

* **titulo:**  Es el titulo que vamos a poner en la ventana modal.

Para crear una ventana modal de componente, llamaremos a la siguient funcion en la clase **_DbpDialogo_**

```javascript
  public abrir(tipo:Type,elemento:ElementRef,dialogoConf:DbpDialogoBaseConf
,providers: Array<Type | Provider | any[]> = [])
:Promise<DbpDialogoRef>{
}
```
**Parámetros**
* **_tipo:Type_**: Es la clase que representa el componente que vamos a inyectar.
* **_elemento:ElementRef_**: Le pasamos el componente que va invocar la ventana modal. (Se puede injectar en el constructor del componente).
* **_dialogoConf:DbpDialogoBaseConf_**: Le pasamos la configuración, para la confirmación.
* **_providers: Array<Type | Provider | any[]> = []_**: Aqui le pasaremos los objetos que vamos a injectar al sistema.

> Ojo: El componente se puede injectar la referencia a la ventana modal con la que estamos trabajando _**DbpDialogoRef**_

A continuación vamos a ver diferentes ejemplos o casuisticas 
* Crear un componente simple.
* Crear un componente, al que le pasamos un dato de entrada y recuperar una salida.

### Componente simple

Lo primero que vamos a hacer es crear el componente en cuestión
```javascript
@Component({
  selector:'ejemplo-simple',
  template:'Ejemplo de componente simple'
})
export class EjemploSimpleComponent{
}
```
Ahora vemos como vamos a invocar la ventana modal.
```javascript
import 
{
DbpDialogo, 
DbpDialogoBaseConf,
DbpDialogoRef
} 
from '../../../core/modal/dialogo';
...
constructor(private elemento:ElementRef,private dialogo:DbpDialogo){
}

  abrirComponenteSimple(){
    this.dialogo.abrir(EjemploSimpleComponent,this.elemento,
        new DbpDialogoBaseConf('Ejemplo para'))
        .then(dialogoRef=>{
          return dialogoRef;
         });
  }
```
### Componente entrada/salida

Lo primero es crear el componente
```javascript
@Component({
  selector:'ejemplo-form',
  template:`
    Ejemplo de componente complejo
<input [(ngModel)]="dato">
<button type="button" class="btn btn-primary" (click)="ok()">
  Ok
</button>
`
})
export class EjemploFormComponent{
  public dato:String;
  constructor(id:ParamId,private dbpDialogoRef:DbpDialogoRef){
     this.dato=id.id;
  }
  
  ok(){
    this.dbpDialogoRef.cerrar();
  }

}

export class ParamId{
  constructor(public id:Number){}
}
```
Ahora vemos como vamos a invocar la ventana modal.

```javascript
import 
{
DbpDialogo, 
DbpDialogoBaseConf,
DbpDialogoRef
} 
from '../../../core/modal/dialogo';
...
constructor(private elemento:ElementRef,private dialogo:DbpDialogo){
}

abrirComponenteComplejo(){
     var id=[provide(ParamId, {useValue:new ParamId(2)})];
    this.dialogo.abrir(EjemploFormComponent,this.elemento
      ,new DbpDialogoBaseConf('Ejemplo para'),id)
      .then(dialogoRef=>{
           console.info('Componente de dentro',dialogoRef.componenteDentro);
           dialogoRef.cuandoCerramos.then((_)=>{
                   console.info('Se cerro el componente'
                    ,dialogoRef.componenteDentro.instance.dato);
           });
      return dialogoRef;
    });  
}
```
> Le pasamos al controlador el parametro Id, para lo cual usuaremos un provide, y cuando cerramos si accedemos ialogoRef.componenteDentro.instance (es el componente que hemos abierto dentro de la ventana modal). Y si accedemos al atributo dato (Como la salida del formulario).

# Como hemos creado las ventanas modales

Para poder trabajar en angular 2, hemos creado un funcionalidad horizontal, para poder trabajar con las ventanas modales. Por cada tipo de ventana modal hemos creado:
* _**Un componente**_: Que es el que representara la ventana modal.
* _**Una plantilla**_: Se ha creado una plantilla por cada ventana modal dialogo.<tipo>.html
* _**Un fichero de configuración**_: Por cada tipo tenemos un fichero de configuración.

Para poder canalizar esto tenemos los diferentes tipos de clases:
*  _**DbpDialogo**_: Esta es la clase que funcionara como un api, con la que vamos a interactuar, desde fuera.
*  _**DbpDialogoRef**_: Esta es la clase que va a mantener el estado, las operaciones y los componentes relacionados con la ventana modal. (Esta abstración nos permite centralizar en un solo objeto comun, los diferentes tipos de componentes y el estado que solo tenga que ver con la ventana modal). Tambien tendremos dos promesas, una de ellas se lanzara cuando se ha cargado la ventana modal, y la otra se lanzara cuando se ha cerrado la ventana modal. A estas dos promesas podemos siempre podemos lanzara operaciones. Este objeto siempre lo podremos injectar en el componente de dentro de la ventana modal y de esa manera sabremos si esta en una ventana modal o no.

En el siguiente diagrama podemos ver como esta compuesto el objeto **DbpDialogoRef**

![analisis](https://raw.githubusercontent.com/blancoparis-tfc/angular2-tfc/master/blob/img/Diagrama%20de%20las%20ventanas%20modales.jpg)

Lo importante es explicar como funciona el ciclo de vida de una ventana modal:

Vamos a ver los pasos que seguimos para crear una ventana modal:

1. Ejecutamos el componente encargado, de bloquear toda la pantalla (_**BlockDialogoComponent**_).
2. Creamos el compoente de ventna modal, que corresponda segun el tipo de ventana.
3. Le pasamos el fichero de configuración, y el fichero de referencia. (Esto queda pendiente de pasarselo como  contexto.
4. Vinculamos el cierre de la ventanamodal al de  quitar el bloqueo de pantalla.
5. Vinculamos el componente,, y lanzamos las promesa que se ha creado la ventana modal.

