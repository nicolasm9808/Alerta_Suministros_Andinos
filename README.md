# Suministros Andinos: solicitudes de clientes clasificadas con IA

Un cliente escribe "necesitamos 10 resmas de papel para el viernes, es urgente". Este sistema entiende el mensaje, lo
relaciona con el cliente y el producto, lo registra en una base de datos y avisa por Telegram si alguien debe atenderlo.

**n8n · Gemini · FastAPI · SQLite · Docker · Telegram**

[Probar la API en línea](https://suministros-andinos-api.onrender.com/docs) · [Ver las capturas del flujo](flujo/evidencias/README.md)

![Flujo completo en n8n](flujo/evidencias/01_flujo.png)

> Nació como una prueba técnica. La empresa, los clientes y los datos son ficticios. Algunos archivos conservan la
> numeración de los ejercicios.

## Qué hace

1. Recibe el correo del cliente y el mensaje en texto libre por un webhook.
2. Gemini lo clasifica: tipo (pedido, consulta o queja), producto, cantidad, urgencia y resumen.
3. Valida la respuesta del modelo. Si llega dañada o incompleta, reintenta una vez y le muestra el error.
4. Busca al cliente y el producto, y guarda la solicitud por medio de una API propia.
5. Alerta por Telegram si hay una queja, urgencia alta, falta de stock o algo que una persona deba revisar.

```
 POST /webhook/solicitud                                   Telegram
 {cliente_email, mensaje}                                  (alertas)
          │                                                    ▲
          ▼                                                    │
 ┌──────────────────────────┐   HTTP    ┌──────────────────────┴───┐
 │ n8n                      │ ────────▶ │ API FastAPI              │
 │ valida → Gemini → valida │           │ /clientes /productos     │
 │ → reintenta → asocia     │           │ /solicitudes             │
 │ → registra → alerta      │           └────────────┬─────────────┘
 └────────────┬─────────────┘                        ▼
              ▼                                   SQLite
   Gemini 3.5 Flash-Lite (JSON con esquema)
```

## Resultados

Prueba con los 5 mensajes del reto, el 20 de octubre de 2026. Los 5 quedaron bien clasificados:

| Mensaje | Qué hizo el sistema | Alerta |
|---|---|---|
| Pedido urgente de 10 resmas | Lo registró con urgencia alta | Urgencia alta |
| Consulta por diademas sin stock | La registró; no es un pedido, así que no alerta | Ninguna |
| Segunda queja por un tóner dañado | La registró como queja con urgencia alta | Queja y urgencia alta |
| Pedido de 6 escritorios cuando hay 3 | Lo registró sin rechazar la venta | Sin stock: faltan 3 |
| Consulta de un correo desconocido | La guardó sin inventar un cliente | Revisión manual |

<img src="flujo/evidencias/08_telegram_sin_stock.png" alt="Alerta de falta de stock en Telegram" width="360">

**También falló, y no perdió solicitudes.** En el servidor, Gemini devolvió errores 503, tardó más de 30 segundos y
escribió mal algunas tildes. En una corrida anterior, un mensaje falló en los dos intentos y quedó en revisión manual,
como estaba previsto. Las [23 capturas](flujo/evidencias/README.md) muestran cada caso, incluida la caída de la API.

La API tiene 27 pruebas automáticas con pytest.

## Demo en línea

La API está publicada en Render y se puede probar desde el navegador:

- [Documentación interactiva](https://suministros-andinos-api.onrender.com/docs): abre un endpoint y elige *Try it out*.
- [Ejemplo](https://suministros-andinos-api.onrender.com/productos/coincidencia?texto=resmas%20de%20papel): busca
  "resmas de papel" y encuentra "Resma papel carta" en el catálogo.

Usa un plan gratuito: si nadie la ha visitado en 15 minutos, la primera respuesta tarda cerca de un minuto. Cualquiera
puede ver lo que se registre, así que no escribas datos reales. La base vuelve a los datos de prueba en cada reinicio.

La demo no incluye n8n, Gemini ni Telegram. El sistema completo estuvo publicado con HTTPS en Google Cloud en octubre de
2026; ese servidor ya está apagado. Quedan las [capturas](flujo/evidencias/README.md) y los
[archivos del despliegue](bonus/README.md), y se puede levantar en local con Docker.

## Cómo ejecutarlo

### Todo con Docker

```bash
cp .env.example .env            # completar las tres variables de abajo
docker compose up -d --build    # API en :8000, n8n en :5678 con el flujo ya importado
python3 flujo/probar_anexo_b.py # envía los 5 mensajes de prueba
```

- `GEMINI_API_KEY`: se crea en [Google AI Studio](https://aistudio.google.com/apikey).
- `TELEGRAM_BOT_TOKEN`: crear un bot con [@BotFather](https://t.me/BotFather) (`/newbot`).
- `TELEGRAM_CHAT_ID`: escribirle al bot y abrir `https://api.telegram.org/bot<TOKEN>/getUpdates`; el número está en
  `message.chat.id`.

`.env` no se sube al repositorio. n8n guarda las llaves como credenciales cifradas, no dentro del flujo.

Enviar una solicitud:

```bash
curl -X POST http://localhost:5678/webhook/solicitud -H 'Content-Type: application/json' \
  -d '{"cliente_email":"compras@ferreteriaeltornillo.com","mensaje":"Buenos días, necesitamos 10 resmas de papel carta para el viernes, es urgente."}'
```

<details>
<summary>Ver la respuesta</summary>

```json
{
  "id": 61,
  "clasificacion": {"tipo": "pedido", "producto": "Resma papel carta", "cantidad": 10, "urgencia": "alta",
                    "resumen": "..."},
  "cliente": {"id": 1, "nombre": "Ferretería El Tornillo"},
  "producto_catalogo": {"id": 1, "nombre": "Resma papel carta", "stock": 340},
  "estado": "pendiente", "sin_stock": false, "requiere_revision": false, "intentos_llm": 1,
  "alertas": [{"condicion": "urgencia_alta", "detalle": "Urgencia alta"}],
  "notificacion": {"requerida": true, "enviada": true, "error": null}
}
```

</details>

### Solo la API (sin llaves)

Requiere Python 3.11 o superior.

```bash
cd api
python3 -m venv .venv && source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt                       # en Windows, además: pip install tzdata
uvicorn app.main:app --reload                         # http://localhost:8000/docs
pytest                                                # 27 pruebas
```

La primera vez crea la base con los datos de prueba. Para volver a los datos originales: `python -m app.db --reset`.

<details>
<summary>n8n sin Docker, consultas SQL y chatbot</summary>

**n8n con npm.** Requiere Node.js 24 o superior, n8n detenido y la API corriendo:

```bash
./flujo/configurar_n8n.sh                    # importa credenciales (desde .env) y flujos, y publica
set -a; source .env; set +a; npx n8n@2.43.8 start
python3 flujo/probar_anexo_b.py
```

O a mano en una instancia existente: importar `flujo/flujo_alertas_error.json` y `flujo/flujo_solicitudes.json`,
crear una credencial **Header Auth** (`x-goog-api-key: <llave>`) y una **Telegram API**, asignarlas a los nodos
*Gemini intento 1/2* y *Enviar alerta / Alertar error técnico*, y publicar el flujo. Si la instancia no permite
`$env`, el nodo *Config y validar entrada* usa valores por defecto (`http://localhost:8000`, `gemini-3.5-flash-lite`);
el chat de Telegram debe definirse ahí.

**Consultas SQL:**

```bash
python3 sql/ejecutar_consultas.py                         # sobre los datos originales
python3 sql/ejecutar_consultas.py api/data/suministros.db # sobre la base de la API
```

**Chatbot:**

```bash
python3 prompts/probar_chatbot.py     # usa GEMINI_API_KEY de .env
```

</details>

## Decisiones que vale la pena mirar

- **El modelo no tiene la última palabra.** Su respuesta se valida; si falla dos veces, la solicitud pasa a una
  persona. El producto se confirma contra el catálogo.
- **Nada se pierde en silencio.** Si se cae la API, el webhook responde 502 y envía una alerta técnica. Si falla
  Telegram, la solicitud ya quedó guardada.
- **Modelo pequeño a propósito.** Gemini Flash-Lite clasificó igual que el modelo más grande en los 5 mensajes.
  En esa comparación tardó cerca de 1 segundo; el grande, de 5 a 50.

Falta autenticación en el webhook y la API, y medir la clasificación con 100 a 200 mensajes etiquetados: 5 mensajes
muestran que funciona, no qué tan preciso es. El detalle está en [decisiones técnicas](docs/decisiones.md).

## Dónde está cada cosa

| Carpeta | Contenido |
|---|---|
| [`flujo/`](flujo/) | Flujos de n8n en JSON, script de prueba y evidencias |
| [`api/`](api/) | API en FastAPI, migración de la base, pruebas y OpenAPI |
| [`prompts/`](prompts/) | Prompt del clasificador; prompt y pruebas de un chatbot de atención |
| [`sql/`](sql/) | Datos de prueba, consultas de análisis y [resultados](sql/resultados_consultas.md) |
| [`deploy/`](deploy/), [`bonus/`](bonus/README.md) | Despliegue en un servidor con Docker y HTTPS |
| [`docs/`](docs/decisiones.md) | Decisiones técnicas, supuestos y mejoras pendientes |
