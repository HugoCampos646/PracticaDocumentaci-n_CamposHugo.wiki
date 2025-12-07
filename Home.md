# Documentación de JavaScript: JSDoc

## Introducción
Este proyecto contiene código **JavaScript** documentado utilizando **JSDoc**, una herramienta que genera documentación HTML a partir de comentarios en el código.
- [Documentación oficial de JSDoc](https://jsdoc.app/)

Con JSDoc se recomienda documentar:

- *Funciones*  
- *Clases y métodos*  
- *Parámetros y valores de retorno*  
- *Objetos y eventos*

---

## Ejemplo de Clase Documentada
```javascript
/**
 * Representa una tarea pendiente.
 * @class
 */
class Tarea {
    /**
     * Crea una nueva tarea
     * @param {number} id - Identificador de la tarea
     * @param {string} title - Título de la tarea
     */
    constructor(id, title) {
        this.id = id;
        this.title = title;
    }

    /**
     * Marca la tarea como completada
     */
    markCompleted() {
        this.completed = true;
    }
}

| Elemento | Descripción |
|----------|-------------|
| Clase `Tarea` | Representa tareas pendientes |
| Método `markCompleted` | Marca una tarea como completada |
| Comentarios JSDoc | Se escriben sobre clases y métodos |
| Salida | Documentación HTML |
