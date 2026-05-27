\# SPEC-H4-TRACKING



\## H4-OBJETIVO

Implementar tracking básico de ubicación y visualización de recorrido en SCR-MAP.



\## H4-REQUISITOS

\- Agregar acciones:

&#x20; - iniciar tracking;

&#x20; - detener tracking.

\- Mantener estado de tracking (activo/inactivo) en capa de presentación.

\- Usar un proveedor de ubicación adecuado (según SDK elegido).

\- Dibujar puntos o línea de recorrido en el mapa.

\- Considerar impacto en batería y evitar trabajo innecesario \[cite:58].



\## H4-RESTRICCIONES

\- NO acoplar la lógica de tracking directamente al widget del mapa.

\- NO ignorar estados de permiso.



\## H4-CRITERIO-DE-ACEPTACION

\- El usuario puede iniciar y detener tracking.

\- El recorrido se dibuja de forma coherente.

\- La app se mantiene estable durante tracking básico.

