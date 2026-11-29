---
description: >-
  Guías para integrar Public API y Webhook API, con una referencia de alcance
  para la API interna de administración.
---

# Bienvenido

Esta es la documentación técnica de **E-MW**, pensada para los equipos de desarrollo que integran un sistema externo con el middleware.

Acá encontrará la documentación de integración externa y una referencia de alcance para la API interna. Las credenciales y la URL de cada ambiente las entrega el equipo de E-MW.

{% hint style="info" %}
¿Busca cómo se usa el panel? Eso está en el [manual de usuario](https://docs.e-middleware.com/).
{% endhint %}

***

## APIs para integradores

### 🔹 Public-API

El servicio de integración principal. Permite consultar órdenes, crear productos, actualizar stock y precios, seguir un envío, servir imágenes de catálogo y extraer datos para reporting.

{% content-ref url="public-api/intro.md" %}
[intro.md](public-api/intro.md)
{% endcontent-ref %}

### 🔹 Webhook-API

Recibe notificaciones de MercadoLibre y mensajes de WhatsApp/Meta. Las operaciones posteriores se ejecutan de forma asíncrona; la lista de rutas refleja el contrato actual.

| Endpoint | Para qué |
| --- | --- |
| `POST /v3/callback/mercadolibre` | Notificaciones de MercadoLibre |
| `GET` · `POST` `/v1/meta/whatsapp/{connector_uid}` | Verificación y recepción de mensajes de WhatsApp |

La referencia de payloads por plataforma está en preparación. El contrato publicado por el servicio está disponible en `/docs.json` y `/docs.yaml` en su host.

## API interna

### 🔹 Control-API

Control-API es consumida por los frontends AMS para administrar usuarios, clientes, roles, conectores y catálogos. No es la API de integración para sistemas externos.

Su especificación OpenAPI (`/docs.json` y `/docs.yaml`) se sirve desde el host configurado para el ambiente. Solicite al equipo de E-MW la URL y el acceso.

***

## Antes de empezar

1. Para Public-API, pida al equipo de E-MW el **token de su conector** y la **URL de su cuenta**.
2. Lea la [guía de autenticación](public-api/autenticacion.md).
3. Pruebe contra el entorno de pruebas antes de apuntar a producción.

Las guías combinan referencias OpenAPI con explicaciones de uso mantenidas manualmente. Revise la especificación publicada por el servicio antes de integrar cambios recientes.
