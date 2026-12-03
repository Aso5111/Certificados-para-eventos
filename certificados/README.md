# Torneo Gamer SENA 2026 – Generador de certificados

## ¿Qué problema resuelve?

Cuando se organiza un torneo o una actividad, preparar certificados uno por uno toma tiempo y puede producir errores al copiar nombres y datos. Este proyecto automatiza esa tarea: lee los datos de un archivo CSV, los combina con una plantilla HTML y genera un certificado personalizado para cada participante. También crea una página índice para abrirlos fácilmente.

## Nuestro evento

El equipo eligió como evento de ejemplo el **Torneo Gamer SENA 2026**, una competencia amistosa de videojuegos. El archivo `participantes.csv` incluye 15 participantes ficticios con diferentes responsabilidades: jugadores, jueces, organizadores, soporte técnico y presentación. Los equipos y juegos son datos de demostración.

## ¿Cómo se usa?

1. Instala Python 3 si todavía no está instalado.
2. Descarga o clona este repositorio y abre la carpeta del proyecto en VS Code o en una terminal.
3. Revisa o edita `participantes.csv` en Excel o VS Code. Conserva los encabezados `nombre`, `rol`, `equipo` y `proyecto`.
4. Si deseas cambiar el diseño, edita `plantilla.html`. Los textos entre llaves dobles, como `{{nombre}}`, se reemplazan con los datos de cada fila del CSV.
5. Ejecuta el programa desde la carpeta del proyecto:

```bash
python generar_certificados.py
```

En Windows también puedes usar:

```bash
py generar_certificados.py
```

6. Se crea la carpeta `certificados` con un archivo HTML por participante y un `index.html` que contiene los enlaces. El índice se abre en el navegador automáticamente.
7. Para guardar un certificado como PDF, ábrelo y presiona **Ctrl + P**. Luego selecciona “Guardar como PDF”.

No es necesario instalar librerías adicionales: el programa utiliza módulos incluidos con Python.

## Ejemplo de un certificado

La siguiente imagen muestra un ejemplo generado con la plantilla del Torneo Gamer SENA 2026:

![Ejemplo de certificado del Torneo Gamer SENA 2026](capturas/certificado_ejemplo.png)

## Archivos principales

| Archivo | Función |
|---|---|
| `generar_certificados.py` | Lee los participantes, completa la plantilla y genera los certificados. |
| `participantes.csv` | Contiene el nombre, rol, equipo y juego/proyecto de cada participante. |
| `plantilla.html` | Define el diseño del certificado y los campos que se personalizan. |
| `certificados/` | Carpeta creada al ejecutar el programa; contiene los certificados y el índice. |
| `capturas/` | Contiene la imagen de ejemplo incluida en este README. |

## Integrantes del equipo

- Alejandro Quintero Mazo
- David Zapata
- Maicol Ramirez
- Juan Esteban Carillo

## Tecnologías utilizadas

- **Python 3:** lectura del CSV y generación de archivos.
- **HTML y CSS:** diseño de los certificados.
- **CSV:** almacenamiento sencillo de los participantes.

## Nota

Los 15 participantes incluidos son ficticios y se usan únicamente como datos de prueba para demostrar el funcionamiento del generador. Se pueden reemplazar por los datos reales del evento antes de utilizarlo.

![alt text](image.png)