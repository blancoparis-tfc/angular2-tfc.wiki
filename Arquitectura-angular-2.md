# Arquitectura de angular 2.
pendiente de hacer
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
2. _**app.component.ts**_:Es el componente base de toda la aplicación, el primero que se carga y desde el que vamos a definir el esqueleto de la aplicación.