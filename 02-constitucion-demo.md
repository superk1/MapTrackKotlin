\# REQ-PROJECT-CONSTITUTION



Este documento define reglas OBLIGATORIAS para cualquier agente de desarrollo que modifique MapTrack Kotlin.



\## REQ-GENERAL

\- El sistema DEBE ser una aplicación Kotlin/KMP formal, no un prototipo informal.

\- El código DEBE ser mantenible, modular y extensible.



\## REQ-AUTH

\- La pantalla inicial DEBE implementar acceso/registro con cuenta Google.

\- La integración de Google Sign-In DEBE alinearse con Credential Manager e instrucciones actuales de Android/Firebase \[cite:200]\[cite:197]\[cite:194].

\- La lógica de autenticación NO DEBE dispersarse en la UI; DEBE concentrarse en componentes dedicados (casos de uso, repositorios, controladores de sesión).



\## REQ-MAP

\- La segunda pantalla principal DEBE ser SCR-MAP.

\- SCR-MAP DEBE mostrar un mapa open source.

\- El agente DEBE priorizar MapLibre Native; solo puede usar otra SDK open source si la justifica técnicamente \[cite:191]\[cite:202]\[cite:189].



\## REQ-STYLE

\- El diseño DEBE ser minimalista y moderno (sin ornamentos innecesarios).

\- La app DEBE reutilizar componentes visuales (botones, campos, contenedores) en lugar de duplicarlos.



\## REQ-KOTLIN

\- El agente DEBE usar Kotlin de manera idiomática:

&#x20; - null-safety;

&#x20; - data classes para modelos y estados;

&#x20; - sealed types para estados finitos;

&#x20; - coroutines para asincronía;

&#x20; - Flow para flujos de datos continuos cuando aplique \[cite:109]\[cite:111]\[cite:63]\[cite:115].



\## REQ-ARCH

\- La arquitectura DEBE separar al menos:

&#x20; - dominio;

&#x20; - datos;

&#x20; - presentación;

&#x20; - integraciones de plataforma.

\- La lógica de autenticación, permisos y tracking NO DEBE mezclarse directamente dentro de componentes de UI.



\## REQ-CODE-QUALITY

\- El agente NO DEBE generar:

&#x20; - archivos monolíticos;

&#x20; - código muerto;

&#x20; - duplicación evitable;

&#x20; - comentarios redundantes generados por IA.

\- El agente DEBE mantener el proyecto apto para evolucionar por hitos.



\## REQ-PERF

\- El agente DEBE tener en cuenta rendimiento, batería y memoria en cualquier funcionalidad de ubicación y tracking \[cite:58].

