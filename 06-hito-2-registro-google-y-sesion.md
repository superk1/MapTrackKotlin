\# SPEC-H2-GOOGLE-AUTH



\## H2-OBJETIVO

Implementar acceso/registro con Google en SCR-LOGIN y manejo básico de sesión.



\## H2-REQUISITOS

\- Integrar Google Sign-In usando Credential Manager y bibliotecas recomendadas \[cite:200]\[cite:197]\[cite:194].

\- Manejar estados de:

&#x20; - inicial;

&#x20; - cargando;

&#x20; - éxito;

&#x20; - error.

\- Actualizar sesión en memoria tras éxito.

\- Navegar a SCR-MAP solo cuando la sesión sea válida.



\## H2-RESTRICCIONES

\- NO dispersar llamadas directas a APIs de autenticación en toda la UI.

\- NO dejar estados ambiguos (ej. usuario parcialmente autenticado).



\## H2-CRITERIO-DE-ACEPTACION

\- El usuario puede iniciar sesión con Google.

\- Los errores de autenticación se muestran de forma clara.

\- Tras éxito, la app navega a SCR-MAP.

