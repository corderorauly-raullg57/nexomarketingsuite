# Tutorial de Nexo Marketing Suite

Guía paso a paso para instalar, configurar y usar Nexo Marketing Suite: una app local que convierte una idea en una campaña completa de marketing con IA gratis.

> Todo se ejecuta en tu PC. Tus ideas, claves y piezas se guardan solo en tu equipo.

---

## 1. Qué necesitas

- **Node.js** instalado (versión 18 o superior). Descárgalo en https://nodejs.org y pulsa siguiente hasta terminar.
- Un navegador moderno (Chrome, Edge, Firefox).
- **Opcional:** un motor de IA para generar textos. La app detecta sola estos motores:
  - **FreeLLMAPI** (app de escritorio, gratis). La app lee su puerto y su clave sin configurar nada.
  - **Ollama** (IA local, sin clave, sin Internet).
  - **OmniRoute**, **OpenRouter** (modelos `:free`) o **NVIDIA NIM** (con clave, opcional).

Si no tienes ningún motor, la app funciona igualmente con **plantillas locales** (modo sin IA).

---

## 2. Arrancar la app

1. Abre la carpeta `MarketingSuite-Pro`.
2. Haz doble clic en **`iniciar.bat`**.
3. Se abre solo el navegador en `http://127.0.0.1:8790`.

Si el puerto 8790 está ocupado, la app usa el siguiente puerto libre. Mira la ventana negra para ver la dirección.

**Importante:** no cierres la ventana negra mientras usas la app. Para apagar la app, ciérrala o pulsa `Ctrl + C` en esa ventana.

---

## 3. Conocer la interfaz

En la barra de la izquierda tienes:

| Sección | Para qué sirve |
|---|---|
| 🏠 **Panel y campaña** | Escribe tu idea y genera toda la campaña de una vez. |
| **Módulos** (Estrategia, Contenido, Conversión, Crecimiento) | Genera una sola pieza concreta (un guion, un email, una landing…). |
| 📚 **Biblioteca** | Historial de todo lo que has generado. |
| 🏷️ **Mi marca** | Tu nombre, público, tono y oferta. Se aplica a todo. |
| ⚙️ **Motor IA** | Estado de los motores, claves y modelos. |

Arriba a la derecha tienes el selector **Modo**:

- 🤖 **IA automática (gratis primero):** usa el primer motor que responda.
- 🧩 **Plantillas locales (sin IA):** crea el texto con plantillas internas, sin Internet y sin motor.

---

## 4. Tu primera campaña en 3 pasos

1. Ve a **Panel y campaña**.
2. Escribe tu idea en el cuadro grande. Ejemplo:
   > Curso online de uñas acrílicas para mujeres que quieren emprender desde casa
3. Marca las piezas que quieres (estrategia, hooks, guion, emails, redes, landing, anuncios, calendario) y pulsa **✨ Generar campaña completa**.

La app genera las piezas una a una y muestra el progreso. Al terminar puedes:

- **📋 Copiar todo** o copiar cada pieza.
- **Descargar en `.md`** para abrir en Word, Notion o cualquier editor.
- Descargar la **landing page en `.html`** listo para publicar.
- Guardar la campaña en la **Biblioteca** (se guarda sola).

> Si un motor falla o tarda, la app pasa al siguiente motor automáticamente. Si ninguno responde, te muestra un aviso con tres botones: **Reintentar**, **🧩 Generar con plantilla local** y **⚙️ Revisar Motor IA**.

---

## 5. Generar una pieza suelta

Entra en cualquier módulo de la barra izquierda. Cada uno tiene su propio formulario corto:

- **Estrategia:** Estrategia de campaña, Oferta irresistible.
- **Contenido:** Guion de video / Reels, Hooks virales, Publicaciones para redes, Calendario de contenido.
- **Conversión:** Secuencia de emails, Landing page, Anuncios pagados, Ventas por WhatsApp / DM, Ficha de producto.
- **Crecimiento:** Artículo SEO, Bios y perfiles, Mejorar copy.

Rellena los campos (los marcados con `*` son obligatorios), pulsa **✨ Generar con IA** y espera el resultado.

Los botones **Limpiar** borran el formulario y **Copiar todo** copia el resultado.

---

## 6. Configurar tu marca (recomendado)

1. Ve a **Mi marca**.
2. Escribe el nombre de tu negocio, tu público, tu tono, tu oferta y lo que te hace diferente.
3. Pulsa **💾 Guardar marca**.

Desde ese momento, todas las generaciones usan esos datos. Se guardan en tu navegador.

---

## 7. Configurar los motores de IA

Entra en **⚙️ Motor IA**. Verás el estado de cada motor: **ACTIVO**, **inactivo** o **sin configurar**.

### 7.1 Orden automático

La app prueba los motores en este orden y usa el primero que funcione:

1. **FreeLLMAPI** (gratis, se detecta solo).
2. **Ollama** (local, gratis, sin clave).
3. **OmniRoute** (opcional).
4. **OpenRouter** (opcional, solo modelos `:free`).
5. **NVIDIA NIM** (opcional, clave `nvapi-…`).

### 7.2 Las claves se escriben una sola vez

1. Pega tu clave en el campo del motor (por ejemplo NVIDIA u OpenRouter).
2. Pulsa **💾 Guardar y comprobar**.

Eso es todo. La clave queda guardada en `datos/config.json` en tu PC.

- Si vuelves a pulsar **Guardar y comprobar** con el campo vacío, la clave guardada **no se borra**. El campo muestra la etiqueta "clave guardada".
- Al arrancar la app, y cada minuto, la app comprueba todos los motores configurados y **activa solos** los que responden. No tienes que volver a activarlos.
- En la cabecera de **Motor IA** ves la hora de la última comprobación. El botón **🔄 Comprobar de nuevo** fuerza una comprobación al momento.

### 7.3 Elegir el modelo

Cada motor muestra una lista de modelos de texto detectados.

- Deja el campo **Modelo** vacío para que la app elija el mejor modelo automático.
- O escribe o elige uno de la lista para fijarlo.
- Si un modelo falla al generar, la app prueba otro modelo del mismo motor antes de pasar al siguiente.

### 7.4 Quitar una clave guardada

No hay botón para borrar claves. Si quieres eliminar una:

1. Cierra la app (ventana negra).
2. Abre `datos/config.json` con el Bloc de notas.
3. Borra la clave de ese motor (deja `"apiKey": ""`) y guarda.
4. Vuelve a abrir `iniciar.bat`.

---

## 8. Biblioteca

Cada pieza generada se guarda sola en la **Biblioteca** de tu navegador (hasta 80 piezas; las más antiguas se van quitando).

- **Buscar** por idea, módulo o texto y **filtrar** por módulo.
- Pulsa una pieza para verla.
- **Copiar** la copia al portapapeles.
- **Descargar `.md`** la guarda como archivo.
- **Eliminar** la borra de la biblioteca.
- **Vaciar biblioteca** borra todas las piezas (pide confirmación).

Si cambias de navegador o borras los datos del navegador, la biblioteca se vacía. Descarga lo importante.

---

## 9. Solución de problemas

**La app no abre.**
Comprueba que Node.js está instalado: abre una terminal y escribe `node -v`. Si da error, instala Node desde https://nodejs.org.

**Un motor dice "inactivo".**
Revisa que la app de ese motor esté abierta (FreeLLMAPI u Ollama) y que la clave sea correcta. Pulsa **🔄 Comprobar de nuevo**. Mira la ventana negra: muestra el motivo del fallo.

**La generación tarda mucho.**
Los modelos gratis pueden tardar. Si pasa de un minuto, la app pasa al siguiente motor. Puedes fijar un modelo más rápido en la lista de **Modelo**.

**No hay Internet o no hay motor.**
Cambia el modo a **Plantillas locales** o pulsa **🧩 Generar con plantilla local** cuando aparezca el aviso. Las plantillas funcionan siempre.

**Quiero empezar de cero.**
En **Mi marca** pulsa **Borrar datos**. Para la biblioteca, pulsa **Vaciar biblioteca**.

---

## 10. Privacidad

- La app corre en tu PC en `127.0.0.1`. No envía datos a ningún servidor propio.
- Las claves se guardan solo en `datos/config.json`. No se comparten.
- Tus ideas se envían únicamente al motor de IA que elijas (o a ninguno, si usas plantillas locales).

---

## 11. Estructura de la carpeta

- `iniciar.bat` — arranque con doble clic.
- `servidor.js` — servidor local y conexión con los motores.
- `public/` — interfaz de la app (HTML, CSS, JS).
- `datos/config.json` — configuración y claves (se crea sola).
- `LEEME.md` — resumen rápido.
- `TUTORIAL.md` — esta guía.
