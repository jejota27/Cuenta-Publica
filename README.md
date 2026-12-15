# Cuenta pública Vilu

Página pública de seguimiento del programa de la Consejería Territorial Ingeniería + LICC.
Los proyectos y la cuenta pública se leen desde una planilla de Google Sheets; las solicitudes llegan por un Google Form.

## Archivos

- `index.html`: la página.
- `config.js`: **el único archivo que tienes que editar**: enlaces de la planilla, el formulario e Instagram.
- `datos.js`: datos de respaldo (se muestran mientras la planilla no esté conectada).
- `assets/`: logos e íconos de pilares (manual de marca NAU).

## 1. Publicar la página (GitHub Pages, gratis)

1. Crea una cuenta en github.com.
2. Crea un repositorio nuevo, **público**, por ejemplo `cuenta-publica`.
3. En el repositorio: *Add file → Upload files*. Arrastra todo el contenido de esta carpeta (incluida la carpeta `assets`). *Commit changes*.
4. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **main** y carpeta **/ (root)**. Guarda.
5. En 1 o 2 minutos la página queda en `https://TU-USUARIO.github.io/cuenta-publica/`.

## 2. Conectar la planilla

1. Sube `Panel cuenta publica Vilu.xlsx` a Google Drive y ábrelo con Google Sheets (*Archivo → Guardar como Hojas de cálculo de Google*).
2. *Archivo → Configuración*: configuración regional **Chile**.
3. *Archivo → Compartir → Publicar en la web*. Elige la pestaña **Proyectos**, formato **Valores separados por comas (.csv)**, y publica. Copia el enlace.
4. Repite con la pestaña **Cuenta pública** y copia ese segundo enlace.
5. En GitHub abre `config.js`, toca el lápiz para editar, pega cada enlace entre las comillas de `proyectosCSV` y `cuentaCSV`, y guarda (*Commit changes*).

Desde ahí, lo que cambies en la planilla aparece en la página en unos 5 minutos. No cambies los títulos de la fila 1 ni los nombres de las pestañas.

## 3. Formulario de solicitudes

1. Crea un Google Form con estas preguntas:
   - Tipo (opción múltiple): Solicitud · Inquietud · Propuesta de proyecto · Reclamo de infraestructura
   - Pilar relacionado (opcional, opción múltiple): los 7 pilares
   - Cuéntame (párrafo, obligatoria)
   - Nombre (opcional)
   - Contacto para responderte (opcional)
2. En *Respuestas*, vincúlalo a una hoja de cálculo **distinta** de la planilla pública, para que las respuestas sigan siendo privadas.
3. *Enviar → enlace*: copia el enlace y pégalo en `formulario` dentro de `config.js`.

## Pilares nuevos

Si escribes en la planilla un pilar que no está entre los 7, la página lo muestra igual con un círculo verde y su inicial. Para darle un ícono propio, sube la imagen a `assets/` y agrégalo a la lista `PIL` en `index.html`.
