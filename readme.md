&lt;p align=&quot;center&quot;&gt;
  &lt;img src=&quot;logo-planexcer.svg&quot; alt=&quot;PlanExcer Logo&quot; width=&quot;110&quot; /&gt;
&lt;/p&gt;

# PlanExcer — Conversor Bidireccional TXT ↔ Excel (Siesa UNOEE)

Aplicación web SPA de un solo archivo construida con Vanilla JS, CodeMirror y ExcelJS para convertir, inspeccionar, editar y validar archivos planos de ancho fijo **Siesa UNOEE** (Alcanos–Sinergy) hacia y desde Excel (`.xlsx`), 100% en el navegador.

---

## Tabla de Contenidos

- [¿Qué es este proyecto?](#qué-es-este-proyecto)
- [Características](#características)
- [Tecnologías](#tecnologías)
- [Cómo empezar](#cómo-empezar)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Contribuir](#contribuir)
- [Patrocina](#patrocina)
- [Licencia](#licencia)

---

## ¿Qué es este proyecto?

**PlanExcer** es una herramienta cliente (sin servidor ni compilación) diseñada para agilizar el trabajo diario con archivos planos contables de ancho fijo de **Siesa UNOEE** (`0000_Inicial`, `0350` Documento Contable V5/V2, `0351-00` Movimiento Contable V5/V4, `0351-01` Movimiento CxC V5, `0351-02` Movimiento CxP V6 y `9999_Final`).

Permite cargar un `.txt` para analizarlo y exportarlo a `.xlsx`, o importar un `.xlsx` (tanto en formato completo como en formato **Siesa Generic Transfer**) para reconstruir el plano `.txt` con longitudes exactas, codificación Windows-1252/UTF-8 y cuadre contable en vivo.

## Características

- **Conversión bidireccional TXT ↔ Excel:** arrastra, pega o abre archivos `.txt` o `.xlsx` desde cualquier parte de la pantalla.
- **Dos modos de vista y exportación Excel:**
  - **Completo:** todas las columnas como texto exacto más hojas `Control` (con fórmulas de conteo y sumas), `Estructura` y `AuxiliarSeccionPlano`.
  - **Siesa Generic Transfer:** recorte automático a las 4 hojas y columnas mínimas requeridas por el importador, recordando tu preferencia en `localStorage`.
- **Conector Dinámico estilo Connekta (IndexedDB):** edita cualquier campo como **Variable** (columna en Excel) o **Fijo** (valor constante por defecto), añade, reordena o elimina campos, y exporta/importa tu configuración en JSON.
- **Generación automática de `0000_Inicial` y `9999_Final`:** completa y re-enumera los consecutivos de forma segura al convertir desde Excel o descargar el `.txt`.
- **Editor CodeMirror e inspector de campo:** resaltado de etiquetas de registro, validación en vivo de longitudes, cuadre contable (Débitos vs. Créditos) e inspector inferior con posición, tamaño y mapeo del campo bajo el cursor.
- **Vista previa virtualizada y edición en vivo:** tabla rápida para miles de filas; doble clic en cualquier celda edita y sincroniza al instante con el `.txt`.
- **Buscador y reemplazador estilo VS Code:** `Ctrl+F` y `Ctrl+H` independientes por panel con soporte para mayúsculas/minúsculas y expresiones regulares.
- **UI/UX cuidada:** panel dividido redimensionable con maximizado independiente, notificaciones tipo Sonner, modo claro/oscuro y modales de descarga con nombre sugerido por fecha y hora.

## Tecnologías

- HTML5 / CSS3 (temas claro y oscuro con variables CSS)
- Vanilla JavaScript (ES6+)
- [CodeMirror 5](https://codemirror.net/5/) (editor de texto plano)
- [ExcelJS](https://github.com/exceljs/exceljs) (lectura y generación de `.xlsx` con fórmulas)
- IndexedDB & `localStorage` (persistencia local de la estructura dinámica y preferencias)

---

## Cómo empezar

No requiere instalación de dependencias ni paso de compilación (solo conexión a internet para cargar CodeMirror y ExcelJS desde CDN):

1. Clona el repositorio:

```bash
git clone <repo-url>
cd <repo-folder>
```

2. Abre `index.html` directamente con doble clic en tu navegador, o sírvelo localmente con cualquier servidor estático:

```bash
npx serve .
```

---

## Estructura del proyecto

- `index.html` — Aplicación SPA completa (HTML, CSS, estructura Siesa embebida y lógica JS).
- `logo-planexcer.svg` — Ícono vectorial del proyecto.
- `README.md` — Documentación principal.

---

## Contribuir

Si quieres contribuir, abre un issue o envía un pull request con cambios claros. Mantén la arquitectura autocontenida de un solo archivo y la compatibilidad con los layouts de Siesa UNOEE.

---

## Patrocina

&lt;p align=&quot;center&quot;&gt;
  &lt;a href=&quot;https://www.buymeacoffee.com/milacho&quot; target=&quot;_blank&quot; rel=&quot;noopener&quot;&gt;
    &lt;img alt=&quot;Buy Me a Coffee&quot; src=&quot;https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=milacho&amp;button_colour=ffdd00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff&quot;&gt;
  &lt;/a&gt;
&lt;/p&gt;

---

## Licencia

Este proyecto está disponible bajo la licencia que el autor prefiera. Agrega un archivo `LICENSE` si deseas especificarla.

---

&lt;p align=&quot;center&quot;&gt;Desarrollado con ❤️ por Milacho&lt;/p&gt;
