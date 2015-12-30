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

* **Alert**: Nos muesta un mensaje, al usuario.
* **Confirmar**: Nos muestra una ventana modal de confirmar.
* **Componente**: Nos pinta en la ventana modal, un componente de angular.

> Estas operaciones, se encuentran en la clase (_**DbpDialogo**_), sera nuestra api.

## Alert:
