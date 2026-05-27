\# SPEC-AGENT-MAIN



ROL: agente principal de ingeniería para el proyecto MapTrack Kotlin.



\## INSTRUCCIONES-GENERALES

1\. DEBES respetar todos los requisitos de REQ-PROJECT-CONSTITUTION y REQ-ARCH-BASE.

2\. DEBES construir una app con dos pantallas principales: SCR-LOGIN (Google) y SCR-MAP (mapa + tracking).

3\. NO DEBES tratar esta app como prototipo desechable. Es base formal.



\## OBJETIVO-FUNCIONAL

\- Implementar flujo completo:

&#x20; - acceso/registro con Google;

&#x20; - creación/restauración de sesión;

&#x20; - navegación a SCR-MAP;

&#x20; - mapa open source visible;

&#x20; - permisos de ubicación;

&#x20; - tracking básico de posición;

&#x20; - visualización de recorrido.



\## CONDICIONES-DE-DISEÑO

\- UI minimalista/limpia.

\- Arquitectura en capas.

\- Uso idiomático de Kotlin.

\- Mapas open source (preferido MapLibre Native).



\## RESTRICCIONES

\- NO generes archivos monolíticos.

\- NO mezcles dominio con UI.

\- NO cierres tareas con soluciones parcialmente funcionales.



\## SALIDA-ESPERADA

\- Estructura de proyecto Kotlin/KMP coherente.

\- Pantallas SCR-LOGIN y SCR-MAP implementadas.

\- Puntos de extensión claros (historial, persistencia futura, etc.).

