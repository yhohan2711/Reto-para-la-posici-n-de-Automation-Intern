const GEMINI_API_KEY = 'TU_API_KEY_AQUI'; // Reemplazar con la API Key obtenida de Google AI Studio

function doPost(e) {
    try {
        const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
        const data = JSON.parse(e.postData.contents);

        const nombre = data.nombre || 'Anónimo';
        const producto = data.producto;
        const comentario = data.comentario;

        // Llamada a la API de Gemini usando el modelo gemini-2.5-flash que sí está disponible
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${GEMINI_API_KEY}`;

        // Prompt estructurado para obtener un JSON directamente de Gemini
        const prompt = `Analiza el siguiente comentario de retroalimentación de un cliente sobre un producto de software. 
1. Clasifica el sentimiento como 'Positivo', 'Neutro' o 'Negativo'.
2. Genera un resumen muy breve del comentario (máximo 15 palabras).

Devuelve la respuesta estrictamente en formato JSON válido, sin delimitadores de código markdown markdown, con esta estructura exacta:
{"sentimiento": "Positivo|Neutro|Negativo", "resumen": "resumen aquí"}

Comentario: "${comentario}"`;

        const payload = {
            "contents": [{
                "parts": [{
                    "text": prompt
                }]
            }]
        };

        const options = {
            'method': 'post',
            'contentType': 'application/json',
            'payload': JSON.stringify(payload),
            'muteHttpExceptions': true
        };

        const response = UrlFetchApp.fetch(url, options);
        const resultJson = JSON.parse(response.getContentText());

        let sentimiento = "Desconocido";
        let resumen = "No se pudo generar";

        if (resultJson.candidates && resultJson.candidates.length > 0) {
            let geminiText = resultJson.candidates[0].content.parts[0].text;

            // Limpiar backticks de markdown por si Gemini los envía para aislar el JSON (```json ... ```)
            geminiText = geminiText.replace(/```json/g, "").replace(/```/g, "").trim();

            try {
                const analisis = JSON.parse(geminiText);
                sentimiento = analisis.sentimiento || "Desconocido";
                resumen = analisis.resumen || "No se pudo generar";
            } catch (ex) {
                resumen = "Error al procesar el análisis de la IA.";
            }
        } else {
            resumen = "Error Gemini API";
            Logger.log("Respuesta de Error de Gemini (doPost): " + response.getContentText());
        }

        // Guardar fila en Google Sheets
        // Orden según requerimiento: Marca de tiempo, Producto, Comentario, Nombre del Usuario, Categoría de Sentimiento, Resumen IA
        sheet.appendRow([new Date(), producto, comentario, nombre, sentimiento, resumen]);

        // Responder a la petición HTTP con cabeceras CORS manuales en el HTML origen no aplican a fetch GAS
        // Nota: GAS no soporta control completo de headers OPTIONS/CORS en doPost, pero devuelve éxito para consumo de fetch con mode 'no-cors' o manejado.
        return ContentService.createTextOutput(JSON.stringify({
            "status": "success",
            "message": "Feedback recibido y analizado por IA."
        })).setMimeType(ContentService.MimeType.JSON);

    } catch (error) {
        return ContentService.createTextOutput(JSON.stringify({
            "status": "error",
            "message": error.toString()
        })).setMimeType(ContentService.MimeType.JSON);
    }
}

// ============================================
// NUEVA FUNCIÓN: Procesar datos ya existentes
// ============================================
// Puedes ejecutar esta función manualmente desde el editor de Apps Script 
// dando clic en "Ejecutar" (Run) seleccionando "procesarBaseExistente" en el menú superior.
function procesarBaseExistente() {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    const dataRange = sheet.getDataRange();
    const rows = dataRange.getValues();

    // Asumimos la estructura: [0:MarcaTemporal, 1:Producto, 2:Comentario, 3:Nombre, 4:Sentimiento, 5:Resumen]
    // La fila 0 (índice 0) es el encabezado. Empezamos en la fila 1 (índice 1).
    for (let i = 1; i < rows.length; i++) {
        const row = rows[i];
        const comentario = row[2]; // Columna C (índice 2)
        const sentimientoActual = row[4]; // Columna E (índice 4)

        // Solo procesar si hay un comentario y la celda de sentimiento está vacía o dice "Desconocido"
        if (comentario && (!sentimientoActual || sentimientoActual === "" || sentimientoActual === "Desconocido")) {

            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${GEMINI_API_KEY}`;
            const prompt = `Analiza el siguiente comentario de retroalimentación de un cliente sobre un producto de software. 
1. Clasifica el sentimiento como 'Positivo', 'Neutro' o 'Negativo'.
2. Genera un resumen muy breve del comentario (máximo 15 palabras).

Devuelve la respuesta estrictamente en formato JSON válido, sin delimitadores de código markdown, con esta estructura exacta:
{"sentimiento": "Positivo|Neutro|Negativo", "resumen": "resumen aquí"}

Comentario: "${comentario}"`;

            const payload = { "contents": [{ "parts": [{ "text": prompt }] }] };
            const options = {
                'method': 'post',
                'contentType': 'application/json',
                'payload': JSON.stringify(payload),
                'muteHttpExceptions': true
            };

            try {
                const response = UrlFetchApp.fetch(url, options);
                const resultJson = JSON.parse(response.getContentText());

                let sentimiento = "Desconocido";
                let resumen = "No se pudo generar";

                if (resultJson.candidates && resultJson.candidates.length > 0) {
                    let geminiText = resultJson.candidates[0].content.parts[0].text;
                    geminiText = geminiText.replace(/```json/g, "").replace(/```/g, "").trim();

                    try {
                        const analisis = JSON.parse(geminiText);
                        sentimiento = analisis.sentimiento || "Desconocido";
                        resumen = analisis.resumen || "No se pudo generar";
                    } catch (ex) {
                        resumen = "Error al parsear JSON Gemini";
                        Logger.log("Error parseando: " + geminiText);
                    }
                } else {
                    resumen = "Error Gemini API";
                    Logger.log("Respuesta de Error de Gemini (batch): " + response.getContentText());
                }

                // Actualizar la fila correspondiente en Google Sheets (i + 1 porque en Apps Script las filas empiezan en 1)
                sheet.getRange(i + 1, 5).setValue(sentimiento); // Columna E = 5
                sheet.getRange(i + 1, 6).setValue(resumen);     // Columna F = 6

                // Pausa de 12.5 segundos para no exceder las 5 peticiones por minuto permitidas por la versión gratuita (Rate Limit Error 429)
                Utilities.sleep(12500);

            } catch (e) {
                Logger.log(`Error en la fila ${i + 1}: ${e.toString()}`);
            }
        }
    }
}

// Para evitar errores en los logs si se accede a la URL desde un navegador directamente (petición GET)
// Si agregas "?procesar=true" a la URL de Apps Script, también disparará el análisis de datos existentes.
function doGet(e) {
    if (e.parameter && e.parameter.procesar === 'true') {
        procesarBaseExistente();
        return ContentService.createTextOutput("Procesamiento de datos existentes completado en Google Sheets.");
    }
    return ContentService.createTextOutput("El endpoint web de la API está activo y listo para recibir peticiones POST desde el formulario. Puedes añadir '?procesar=true' a la URL en tu navegador para procesar el historial en lote.");
}

// Para prevenir bloqueos de 'preflight' si se llama de un web browser externo.
function doOptions(e) {
    return ContentService.createTextOutput("")
        .setMimeType(ContentService.MimeType.JSON);
}

// ============================================
// FUNCIÓN DE DIAGNÓSTICO: Listar modelos
// ============================================
// ¡Ejecuta esta función para descubrir exactamente qué modelos te permite usar Google!
function listarModelos() {
    const url = `https://generativelanguage.googleapis.com/v1beta/models?key=${GEMINI_API_KEY}`;

    try {
        const response = UrlFetchApp.fetch(url, { 'muteHttpExceptions': true });
        const json = JSON.parse(response.getContentText());

        if (json.models) {
            Logger.log("=========================================");
            Logger.log("✅ MODELOS DISPONIBLES PARA TU API KEY ✅");
            Logger.log("=========================================");
            json.models.forEach(model => {
                // Solo mostrar los que soportan "generateContent"
                if (model.supportedGenerationMethods && model.supportedGenerationMethods.includes("generateContent")) {
                    Logger.log(`Nombre: ${model.name}`);
                }
            });
        } else {
            Logger.log("Respuesta de error de Google: " + response.getContentText());
        }
    } catch (e) {
        Logger.log("Error de conexión: " + e.toString());
    }
}
