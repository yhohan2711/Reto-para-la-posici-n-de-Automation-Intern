# Documentación Técnica – Sistema Automatizado de Recolección y Análisis de Feedback con IA

Este documento contiene las instrucciones claras de cómo instalar, configurar y utilizar el sistema automatizado desarrollado como solución al reto técnico para la posición de **Automation Support Intern** en Alegra.

El sistema está diseñado para capturar el feedback de los usuarios mediante una interfaz web moderna, enviarlo mediante una API personalizada hacia Google Sheets y aprovechar la inteligencia artificial generativa de Google (Gemini) para analizar el sentimiento y resumir el mensaje de forma instantánea.

---

## 1. Instrucciones de Instalación y Configuración

El proyecto funciona dentro del ecosistema "Serverless" y gratuito de Google Workspace. Siga las fases a continuación detalladamente para levantar el sistema desde cero.

### Fase 1: Configurar la Base de Datos (Google Sheets)

La hoja de cálculo actuará como base de datos central.

1. Ingrese a [Google Sheets](https://sheets.google.com/) y cree una hoja de cálculo nueva ("En blanco").
2. Nómbrela, por ejemplo: **"Alegra Feedback DB"**.
3. En la primera fila (Cabecera), escriba de la columna **A** a la **F** los siguientes títulos exactos:
   - **A**: Marca de tiempo
   - **B**: Producto
   - **C**: Comentario
   - **D**: Nombre del Usuario
   - **E**: Categoría de Sentimiento
   - **F**: Resumen IA

### Fase 2: Configurar el Motor con IA (Google Apps Script)

Aquí configuraremos el script que actuará como intermediario (Backend) recibiendo peticiones del frontend y consultando la IA.

1. En la misma ventana de su Google Sheets recién creado, vaya al menú superior: **Extensiones** > **Apps Script**.
2. Se abrirá un editor de código nuevo. Borre cualquier código existente (`function myFunction() {...}`).
3. Copie todo el código contenido en el archivo **`gas_apps_script.js`** provisto en este proyecto y péguelo en el editor de Apps Script en la nube.
4. Obtenga una API Key de Gemini:
   - Ingrese a [Google AI Studio](https://aistudio.google.com/app/apikey) con su cuenta.
   - Haga clic en "Create API Key" y seleccione un proyecto de Google Cloud existente o cree uno nuevo.
   - Copie esa clave secreta.
5. Regrese al editor de Apps Script. En la **línea 1** del código, reemplace el texto indicativo introduciendo su clave:
   ```javascript
   const GEMINI_API_KEY = 'SU_CLAVE_AQUI'; 
   ```
6. Haga clic en el **ícono del disquete** 💾 en la barra superior para guardar el proyecto.

### Fase 3: Desplegar el Webhook (Endpoint Público)

Para que el formulario en internet pueda enviar la información a Google Sheets, debemos publicar nuestro script.

1. En el editor de Apps Script, arriba a la derecha haga clic en el botón azul **Implementar** (Deploy) > **Nueva implementación**.
2. En el menú de la izquierda que dice "Seleccionar el tipo", elija el ícono de engranaje ⚙️ y seleccione **Aplicación web**.
3. Complete la configuración exactamente así:
   - **Descripción**: "Deploy v1 Feedback Alegra"
   - **Ejecutar como**: "Yo (`su_correo@gmail.com`)"
   - **Quién tiene acceso**: "**Cualquier persona**" *(Vital para que cualquier cliente pueda enviar el formulario).*
4. Haga clic en **Implementar**.
5. *Seguridad de Google:* Le pedirá autorizar su propia cuenta. Seleccione su cuenta de Google -> *"Avanzado"* -> *"Ir a [Proyecto] (inseguro)"* -> *"Permitir"*.
6. Al finalizar, aparecerá un cuadro con una URL larga debajo de "URL de la aplicación web". **Cópiela**.

### Fase 4: Conectar la Interfaz (Frontend)

Con nuestro "backend" funcionando en la nube, ahora conectaremos la página web que verá el cliente.

1. En la carpeta de este proyecto, abra el archivo **`index.html`** usando cualquier editor de texto o código (Notepad, VS Code, etc.).
2. Vaya hasta la parte final del archivo y busque la **línea de la variable `APP_SCRIPT_URL`** (alrededor de la línea 260).
3. Reemplace la URL que está entre comillas con la URL pública que acaba de copiar en el Paso 3. Por ejemplo:
   ```javascript
   const APP_SCRIPT_URL = 'https://script.google.com/macros/s/xyz123.../exec';
   ```
4. Guarde el archivo `index.html`. 
5.  *¡El sistema técnico ya está montado y listo para recibir clientes!*

### Fase 5: Configurar Visualización (Dashboard en Looker Studio)

Para ver las métricas requeridas:
1. Ingrese a [Looker Studio](https://lookerstudio.google.com/).
2. Haga clic en **Crear** > **Informe**. En "Conectores", seleccione **Google Sheets**.
3. Seleccione la hoja "Alegra Feedback DB" de la Fase 1. Asegúrese de que la casilla *"Usar la primera fila como encabezado"* esté marcada, y dé clic en *"Añadir"*.
4. Construya los gráficos del tablero:
   - **Filtros requeridos**: Menú principal > "Añadir un control" > "Lista desplegable". Hágalo 3 veces definiendo como Dimensión los campos requeridos: `Marca de tiempo`, `Categoría de Sentimiento` y `Producto`.
   - **Volumen por producto**: Añada un gráfico circular. Dimensión: `Producto`. Métrica: `Recuento`.
   - **Volumen de Sentimientos**: Añada un gráfico de barras. Dimensión: `Categoría de Sentimiento`.
   - **Log**: Añada un elemento de "Tabla" tradicional exponiendo `Comentario` y `Resumen IA`.

---

## 2. Instrucciones de Uso y Operación

### Recibiendo Feedback (Operación Estándar)
1. Para poner la interfaz a disposición del usuario, simplemente aloje el archivo `index.html` en un servidor o servicio gratuito como GitHub Pages o abra el archivo directamente en su navegador local dando doble clic.
2. El usuario final llenará su información y comentario.
3. Al dar "Enviar", los datos viajan al Apps Script. Este invoca a **Google Gemini 2.5 Flash** en milisegundos para puntuar la emoción y extraer la idea principal en pocas palabras. Finalmente se guarda la fila en Google Sheets.
4. El Dashboard en Looker Studio leerá esta entrada automáticamente para mostrar los indicadores de satisfacción actualizados.

### Procesando "Feedback en Lote" de registros pasados
Se incluyó dentro de `gas_apps_script.js` una funcionalidad exclusiva del desarrollador para evaluar filas antiguas que no tengan los datos llenados por la IA:
1. Desde el editor de código **Google Apps Script**, mire la barra superior al lado del botón "Ejecutar".
2. Abra la lista desplegable de funciones y seleccione **`procesarBaseExistente`**.
3. Haga clic en **Ejecutar**.
4. ¡El script escaneará toda su base de datos de Sheets! Si encuentra una celda con un "Comentario" pero sin la columna de "Sentimiento" (Vacía o Desconocida), llamará a la API y completará esos datos pendientes. 
   *(Nota: Se limitó explícitamente la velocidad a 1 fila cada 12.5 segundos para respetar los límites estrictos de "Rate Limiting" impuesto a la capa gratuita de Google Gemini).*
