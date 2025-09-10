# Flujo n8n: Búsqueda de hospedaje desde WhatsApp (Airbnb + IA)

Este proyecto automatiza la **búsqueda de hospedaje** enviando una solicitud por **WhatsApp**. El flujo en **n8n**:
1) recibe el mensaje/nota de voz →
2) usa **IA** para entender destino, fechas, huéspedes y presupuesto →
3) consulta **Airbnb** vía **Apify** →
4) formatea los hallazgos →
5) responde por **WhatsApp**.

> Archivo del flujo listo para importar: `BusquedaHospedajeWhatsApp.json`  
> (Incluido junto a este README).

---

## 🚀 Arquitectura (alto nivel)

```
WhatsApp (Cloud API) → [Webhook (n8n)]
        └─► CONVERTIR (Function)
             └─► CODE (Function)
                  └─► IA1 (Transcribe Audio / Whisper)   ┐ (opcional si llega voz)
[Webhook] ───────────────────────────────────────────────┘
                  └─► IA - Message Analyzer (OpenAI Chat)
                       └─► Apify/Actor Airbnb (HTTP Request: Run)
                            └─► Apify Dataset (HTTP Request: Get items)
                                 └─► Limit (Item Lists: Keep N)
                                      └─► Code - Format (Function)
                                           └─► Loop Over Items (Split in Batches)
                                                └─► HTTP Request (Logs/Extras, opcional)
                                                     └─► Extract from File (Move Binary Data, opcional)
                                                          └─► WhatsApp OUT (HTTP Request)
```

---

## ✅ Requisitos previos

- **n8n** v1.40+ (recomendado Docker/desktop/server).
- **WhatsApp Cloud API** (Meta): número habilitado, `PHONE_ID`, `ACCESS_TOKEN`, webhook verificado.
- **Apify** con acceso a un **Actor** que obtenga listados de **Airbnb** (o dataset equivalente); `APIFY_TOKEN`.
- **OpenAI**: `OPENAI_API_KEY` para *Whisper* (transcripción) y *GPT* (extracción/estructura).
- Conocimientos básicos de **HTTP Request** en n8n y variables de credenciales.

> **Privacidad:** cumpla términos de uso de las plataformas y leyes locales (consentimiento del usuario, uso de datos y scraping).

---

## 🔐 Variables y credenciales sugeridas

Configure como **Credentials** o **Environment Variables** en n8n:

- `WHATSAPP_PHONE_ID` — ID del número en Meta.
- `WHATSAPP_TOKEN` — *Permanent Access Token* (Bearer).
- `OPENAI_API_KEY` — clave de OpenAI.
- `APIFY_TOKEN` — token para ejecutar/leer actores/datasets.
- `APIFY_ACTOR_ID` — ID o slug del actor de Airbnb en Apify.
- `MAX_RESULTS` — p. ej. `5`.

> En **HTTP Request → Authentication** use **Header Auth** o **Generic Credential** para inyectar:  
> `Authorization: Bearer {{$credentials.whatsappToken}}`

---

## 📦 Importar el flujo

1. Descargue `BusquedaHospedajeWhatsApp.json`.
2. En n8n: **Workflows → Import from File** y seleccione el JSON.
3. Abra el workflow y verifique las credenciales de cada nodo (ver sección siguiente).

---

## 🧩 Nodos y configuración (paso a paso)

> Los nombres de los nodos coinciden con el diagrama/JSON para que sea fácil ubicarlos.

### 1) `WHATSAPP-IN` (Webhook)
- **Node:** *Webhook*
- **HTTP Method:** `POST`
- **Path:** `whatsapp-in`
- **Response:** `JSON` (200) con `{ "status": "ok" }`.
- **En Meta Developers:** apunte el webhook a `https://TU_N8N_HOST/webhook/whatsapp-in` y verifique los campos `messages`, `message_template_status` (al menos `messages`).

**Payload típico (texto):**
```json
{
  "entry": [{
    "changes": [{
      "value": {
        "messages": [{
          "from": "5917xxxxxxx",
          "type": "text",
          "text": { "body": "busco hospedaje en Lima del 20 al 23 nov para 3 personas, $80/noche" }
        }]
      }
    }]
  }]
}
```
**Mapper inicial:** extraer `body` a `items[0].json.message`.

---

### 2) `CONVERTIR` (Function)
- **Node:** *Function*
- **Código base:**
```js
return [{ json: { message: $json.entry?.[0]?.changes?.[0]?.value?.messages?.[0]?.text?.body || "" } }];
```
- Sanitiza y deja un solo campo `message` con el texto del usuario.

---

### 3) `CODE` (Function)
- Normaliza el mensaje y crea placeholders:
```js
const msg = ($json.message || "").trim();
return [{
  json: {
    raw: msg,
    locale: "es-BO",
    tz: "America/La_Paz"
  }
}];
```

---

### 4) `IA1` (Transcribe Recording) *(opcional)*
- **Node:** *OpenAI → Speech to Text (Whisper)*.
- **Entrada:** si `type === "audio"`, pasar el binario.
- **Salida esperada:** `transcript` (texto).  
- Si no hay audio, saltar este nodo (use un **IF** o enrute solo cuando sea necesario).

---

### 5) `IA - Message Analyzer` (OpenAI Chat)
- **Node:** *OpenAI → Chat*
- **Instrucciones (Prompt del Sistema):**
```
Eres un extractor de intención para búsqueda de hospedaje. 
Devuelve SIEMPRE un JSON estricto con las claves:
city, check_in, check_out, guests, budget_per_night, currency.
Fechas en ISO-8601 (YYYY-MM-DD). guests entero. Si falta dato, usa null.
```
- **Prompt del Usuario:** `{{$json.raw || $json.message}}`.
- **Ejemplo de salida:**
```json
{
  "city": "Lima",
  "check_in": "2025-11-20",
  "check_out": "2025-11-23",
  "guests": 3,
  "budget_per_night": 80,
  "currency": "USD"
}
```

---

### 6) `Airbnb-RunActors` (HTTP Request → Apify Run)
- **Node:** *HTTP Request*
- **Method:** `POST`
- **URL:** `https://api.apify.com/v2/acts/{{ $env.APIFY_ACTOR_ID }}/runs?token={{ $env.APIFY_TOKEN }}`
- **Body (JSON) — ejemplo de input:**  
```json
{
  "search": {
    "city": "{{$json.city}}",
    "checkIn": "{{$json.check_in}}",
    "checkOut": "{{$json.check_out}}",
    "adults": "{{$json.guests}}",
    "maxPrice": "{{$json.budget_per_night}}"
  }
}
```
- **Keep Response:** `Yes`. Guarde `data.defaultDatasetId` como `datasetId` (use *Set* o *Code*).

---

### 7) `Airbnb-GetItems` (HTTP Request → Apify Dataset)
- **Method:** `GET`
- **URL:** `https://api.apify.com/v2/datasets/{{ $json.datasetId || $node["Airbnb-RunActors"].json.data.defaultDatasetId }}/items?token={{$env.APIFY_TOKEN}}`
- **Query tips:** agregue `limit=50&clean=true` para datos limpios.
- **Salida:** array de alojamientos.

---

### 8) `Limit` (Item Lists → Keep N)
- **Node:** *Item Lists*
- **Operation:** `Limit`
- **Max items:** `{{$env.MAX_RESULTS || 5}}`

---

### 9) `Code-Format` (Function)
- Construye texto WhatsApp por ítem:
```js
return items.map((it, i) => {
  const x = it.json;
  const price = x.price || x.pricePerNight || x.rate || "N/D";
  const link = x.url || x.listingUrl || "N/D";
  const title = x.title || x.name || `Alojamiento ${i+1}`;
  const city = x.city || "—";
  const line = `🏠 ${title}\n📍 ${city}\n💵 ${price} / noche\n🔗 ${link}`;
  return { json: { text: line } };
});
```

---

### 10) `Loop Over Items` (Split in Batches)
- **Batch Size:** `1`
- Permite enviar los resultados uno por uno (y pausar si lo desea).

---

### 11) `HTTP Request` (Opcional: logs/otros sistemas)
- **Method:** `POST`
- **URL:** su endpoint de auditoría.
- **Body:** `{{$json}}`

---

### 12) `Extract from File` (Move Binary Data) *(opcional)*
- Si el dataset trae imágenes base64, conviértalas a binario para adjuntarlas en WhatsApp.
- **Operation:** `Binary to JSON` o viceversa según su caso.

---

### 13) `WHATSAPP-OUT` (HTTP Request → WhatsApp Cloud API)
- **Method:** `POST`
- **URL:** `https://graph.facebook.com/v18.0/{{ $env.WHATSAPP_PHONE_ID }}/messages`
- **Headers:**  
  - `Authorization: Bearer {{$env.WHATSAPP_TOKEN}}`  
  - `Content-Type: application/json`
- **Body (texto dentro de 24h de sesión):**
```json
{
  "messaging_product": "whatsapp",
  "to": "{{ $json.userPhone || $json.from || $node['WHATSAPP-IN'].json.entry[0].changes[0].value.messages[0].from }}",
  "type": "text",
  "text": { "preview_url": false, "body": "{{$json.text}}" }
}
```
> Si la conversación NO está dentro de la ventana de 24h, use **message templates** aprobados por Meta.

---

## 📘 Uso esperado (del lado del usuario)

- El usuario escribe por WhatsApp algo como:  
  `Busco hospedaje en Lima del 20 al 23/11 para 3 personas ~80 USD/noche.`
- El bot devuelve hasta `MAX_RESULTS` alternativas con **título, ciudad, precio y enlace**.
- Si falta información (fechas, ciudad, etc.), configure un **mensaje de aclaración** con OpenAI para completar.

---

## 🧪 Pruebas rápidas

- **Webhook local**: pruebe con `curl` contra `/webhook-test/whatsapp-in` (si usa *Test URL* de n8n) con un JSON mínimo.
- **WhatsApp Cloud**: use el *Test number* y *Try It* en Meta Developers.
- **Apify**: ejecute el Actor desde el dashboard con valores reales y verifique el `datasetId`.

---

## 🛡️ Buenas prácticas y límites

- **Debounce/Rate limit** al enviar múltiples mensajes a WhatsApp (pequeños `wait` entre lotes).
- **Validación de fechas**: check-out > check-in; formato ISO; TZ consistente.
- **Errores controlados**: ruta alternativa si Apify no retorna resultados (mensaje al usuario + sugerencias).
- **Privacidad**: no guarde números ni historial sin consentimiento.
- **Plantillas WhatsApp** para mensajes fuera de 24h o notificaciones proactivas.
- **Observabilidad**: registre métricas básicas (conteo consultas, tiempo de respuesta, errores).

---

## 🔧 Checklist de despliegue

1. Crear credenciales en n8n: `WHATSAPP_TOKEN`, `WHATSAPP_PHONE_ID`, `OPENAI_API_KEY`, `APIFY_TOKEN`, `APIFY_ACTOR_ID`.
2. Importar `BusquedaHospedajeWhatsApp.json`.
3. Editar cada nodo y asignar la credencial/variables.
4. Publicar el **Webhook** y verificar desde Meta Developers.
5. Probar consulta de ejemplo desde el número de prueba de WhatsApp.
6. Ajustar `MAX_RESULTS` y el formato de salida.
7. Añadir manejo de errores/ramas “sin resultados”.
8. Activar el workflow y monitorear.

---

## ❓Troubleshooting

- **401 en WhatsApp**: token vencido o encabezado mal formado.
- **403 al enviar mensajes**: conversación fuera de 24h y sin plantilla aprobada.
- **Apify sin resultados**: cambie filtros (fechas/budget), revise input schema del Actor.
- **Lentitud**: algunos actores tardan. Considere *polling* con un pequeño `Wait` antes del `GetItems`.
- **Transcripción vacía**: revise tipo de mensaje y mime-type; Whisper requiere audio válido.

---

## 📄 Licencia y notas

- Use este flujo como base; cada plataforma tiene sus **Términos y Políticas**.
- Airbnb puede limitar el scraping: revise el cumplimiento y alternativas oficiales donde aplique.
- © Tu empresa/equipo — Personalízalo según tus necesidades.
