\# REQ-APP-OVERVIEW



\## REQ-APP-ID

La aplicación SE DENOMINARÁ "MapTrack Kotlin".



\## REQ-APP-TYPE

La aplicación DEBE ser una app móvil construida en Kotlin o Kotlin Multiplatform orientada a:

\- autenticación inicial con cuenta Google;

\- visualización de mapa en una segunda pantalla;

\- tracking básico de ubicación del dispositivo.



\## REQ-APP-USERS

El usuario objetivo ES un usuario final que requiere:

\- acceso sencillo mediante cuenta Google;

\- una UI clara, minimalista y moderna;

\- una segunda pantalla para ver su posición y recorrido.



\## REQ-APP-FLOWS

La aplicación DEBE soportar al menos estos flujos:

1\. Abrir app.

2\. Mostrar pantalla de acceso/registro con Google.

3\. Completar acceso mediante Google.

4\. Crear o restaurar sesión.

5\. Navegar a la pantalla de mapa.

6\. Solicitar permiso de ubicación.

7\. Iniciar tracking.

8\. Visualizar posición actual y recorrido básico.

9\. Detener tracking.



\## REQ-APP-SCREENS

La aplicación DEBE exponer, como mínimo:

\- SCR-LOGIN: pantalla de acceso/registro con Google.

\- SCR-MAP: pantalla de mapa y tracking accesible solo tras autenticación.



\## REQ-APP-STYLE

La UI DEBE seguir un estilo minimalista y moderno:

\- jerarquía visual clara;

\- pocos colores principales;

\- componentes repetibles;

\- estados de carga y error discretos;

\- espaciado generoso y tipografía legible \[cite:195]\[cite:201].



\## REQ-APP-MAP-SDK

El mapa DEBE usar una solución open source:

\- PREFERIDO: MapLibre Native \[cite:191]\[cite:202].

\- ALTERNATIVO (Android): osmdroid basado en OpenStreetMap \[cite:189].



\## REQ-APP-OUT-OF-SCOPE

Quedan FUERA del alcance inicial:

\- backend complejo;

\- historial persistente avanzado;

\- sincronización multiusuario;

\- analítica avanzada;

\- funcionalidades sociales.

