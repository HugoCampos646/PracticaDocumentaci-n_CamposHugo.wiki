# **PÁGINA 2 – PHP y phpDocumentor**

```md
# Documentación de PHP: phpDocumentor

## Introducción
Este proyecto contiene código **PHP** documentado utilizando **phpDocumentor**, que genera documentación web a partir de bloques de comentarios llamados *DocBlocks*.  
- [Documentación oficial de phpDocumentor](https://www.phpdoc.org)

Se recomienda documentar:

- **Clases**  
- **Métodos**  
- **Propiedades**  
- **Parámetros y retornos**  

---

## Ejemplo de Clase Documentada
```php
/**
 * Clase Usuario
 *
 * Representa un usuario dentro del sistema.
 *
 * @package App
 */
class Usuario
{
    /**
     * ID único del usuario
     *
     * @var int
     */
    private int $id;

    /**
     * Establece un nuevo nombre
     *
     * @param string $nombre
     */
    public function setNombre(string $nombre): void {
        $this->nombre = $nombre;
    }
}

| Elemento | Descripción |
|----------|-------------|
| Clase `Usuario` | Representa un usuario dentro del sistema |
| Propiedad `$id` | Identificador único del usuario |
| Método `setNombre` | Permite actualizar el nombre del usuario |
| DocBlock | Comentario que genera documentación HTML con phpDocumentor |
