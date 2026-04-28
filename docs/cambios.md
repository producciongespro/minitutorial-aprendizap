# Cambios realizados

## HTML
- Actualizado `lang` en `<html>` de `en` a `es`.
- Corregidas las rutas de imagen para usar `/` en lugar de `\`.
- Ajustado el `onclick` del botón `Estudiante` para llamar correctamente a `openCity(event, 'Estudiante')`.
- Eliminados los elementos `<p>` envolventes dentro de las listas `<ul>` para mejorar la semántica HTML.
- Reemplazado `<b>` por `<strong>` donde el texto tiene importancia semántica.
- Eliminado el `<br>` innecesario dentro del contenido principal.
- Añadidos roles ARIA a la navegación de pestañas y controles de pestañas para mejorar accesibilidad.
- Añadido `rel="noopener noreferrer"` a enlaces externos con `target="_blank"`.
- Mejorado el texto `alt` del enlace de imagen para describir la acción.

## Script
- Corregido error de sintaxis en `bancoDeDatos.mision`: `<li<<p>` a `<li><p>`.
- Reemplazado `<b>` por `<strong>` en todo el contenido HTML embebido.
- Eliminado `onclick='alert("Abriendo plataforma...")'` de enlaces y añadido `target='_blank' rel='noopener noreferrer'`.
- Añadido `rel='noopener noreferrer'` a todos los enlaces externos.
- Actualizado `openCity` para manejar atributos ARIA `aria-selected` en pestañas.
- Cambiado `var` por `let` en bucles para mejor práctica.
- Probado funcionamiento: pestañas cambian correctamente, contenido se muestra, enlaces seguros.
