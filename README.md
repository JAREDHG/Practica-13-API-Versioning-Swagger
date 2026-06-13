# Práctica 12: Módulo de Tiempo Real

Esta práctica implementa la funcionalidad de Broadcasting en tiempo real utilizando Laravel Reverb para la gestión de eventos y Laravel Echo para la comunicación en el cliente (Frontend).

# Arquitectura Técnica

El sistema permite notificar al administrador sobre el estado del inventario y nuevos pedidos sin necesidad de recargar la página.

- **Backend:** Laravel 11 + Sanctum (Autenticación).
- **WebSockets:** Laravel Reverb (Servidor de sockets dedicado).
- **Frontend:** Vue.js 3 + Laravel Echo.
- **Gestión de Datos:** MariaDB.


## Configuración del Sistema

Para la puesta en marcha del módulo de broadcasting, se realizaron las siguientes configuraciones clave:

- **Driver de Broadcast:** Configurado a BROADCAST_CONNECTION=reverb en el archivo .env.
- **Canales Privados:** Definición de rutas en routes/channels.php con validación de roles basada en el modelo User.
- **Seguridad:** Implementación de auth:sanctum para asegurar que solo usuarios con rol de administrador puedan suscribirse a canales sensibles.

**Desarrollado por:** Jared Hernández González - Universidad Politécnica de Texcoco (UPTex) 