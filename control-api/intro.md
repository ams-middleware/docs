# Control API

Control API es una API interna consumida por los frontends AMS para administración y configuración. No es la API pública que deben integrar tiendas, ERPs o marketplaces externos; para eso, consulte [Public API](../public-api/intro.md).

El servicio publica su contrato OpenAPI en `/docs.json` y `/docs.yaml` en el host asignado al ambiente. Solicite la URL y los permisos al equipo de E-MW. El acceso y la autenticación dependen de la operación.

