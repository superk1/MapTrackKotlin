\# SPEC-H3-MAP-PERMISSIONS



\## H3-OBJETIVO

Implementar SCR-MAP con mapa open source y permisos de ubicación.



\## H3-REQUISITOS

\- Integrar un mapa open source en SCR-MAP (preferido MapLibre Native; alternativa osmdroid) \[cite:191]\[cite:202]\[cite:189].

\- Solicitar permiso de ubicación al usuario cuando sea necesario.

\- Modelar estados de permiso:

&#x20; - no-solicitado;

&#x20; - concedido;

&#x20; - denegado.

\- Reflejar visualmente el estado de permiso.



\## H3-RESTRICCIONES

\- NO incrustar la solicitud de permisos en múltiples lugares de la UI.

\- NO bloquear indefinidamente la UI si el usuario deniega permiso.



\## H3-CRITERIO-DE-ACEPTACION

\- El mapa se muestra en SCR-MAP después de la autenticación.

\- El flujo de permisos sigue las guías modernas de Android.

\- El estado de permiso es observable y comprobable.

