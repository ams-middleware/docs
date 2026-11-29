---
description: >-
  Webhook-API recibe las notificaciones que las plataformas externas envían al
  middleware.
---

# Intro

**Webhook-API** recibe eventos de plataformas externas. El contrato actual incluye notificaciones de MercadoLibre y mensajes de WhatsApp/Meta; no ofrece un callback genérico por conector.

## URL base

| Entorno | URL base |
| --- | --- |
| Producción | `https://webhook.e-middleware.ar` |
| Pruebas (beta) | `https://webhook.beta.e-middleware.com` |

## Endpoints

| Método | Ruta | Para qué |
| --- | --- | --- |
| `POST` | `/v3/callback/mercadolibre` | Notificaciones de MercadoLibre. Órdenes y etiquetas se buscan en segundo plano. |
| `GET` | `/v1/meta/whatsapp/{connector_uid}` | Verificación del webhook mediante challenge de Meta. |
| `POST` | `/v1/meta/whatsapp/{connector_uid}` | Recepción de mensajes de texto de WhatsApp. |

## Cómo se configura

Para WhatsApp/Meta, cargar esta URL en la configuración del webhook:

```
https://webhook.e-middleware.ar/v1/meta/whatsapp/SU_CONECTOR
```

El equipo de E-MW indica el `connector_uid` y el token de verificación que corresponden a la integración.

## Qué mirar

* **La recepción es asíncrona.** Un `200` confirma que se recibió la notificación; no confirma el resultado de la operación posterior.
* **Las plataformas pueden repetir eventos.** La respuesta y el tratamiento de repeticiones dependen de cada integración.
* Cada plataforma define su propio formato de cuerpo y su propio esquema de verificación. Consulte con el equipo de E-MW al dar de alta un conector nuevo.

El contrato OpenAPI del servicio está disponible en [`/docs.json`](https://webhook.e-middleware.ar/docs.json) y [`/docs.yaml`](https://webhook.e-middleware.ar/docs.yaml). La guía detallada de payloads por plataforma está en preparación.
