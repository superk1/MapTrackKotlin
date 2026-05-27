\# KOTLIN\_PROJECT\_CONSTITUTION



Este documento define la normatividad base para proyectos Kotlin / Kotlin Multiplatform asistidos por IA. 



Todos los agentes de desarrollo que modifiquen un proyecto bajo esta constitución DEBEN cumplir estas reglas.



\## 1. Identidad y alcance



1.1 El proyecto DEBE estar implementado principalmente en Kotlin, con opción de usar Kotlin Multiplatform cuando se comparta lógica entre plataformas.  

1.2 El proyecto DEBE tratarse como producto formal, no como prototipo desechable.  

1.3 El objetivo funcional específico del proyecto DEBE definirse en un documento de tipo REQ-APP-OVERVIEW.



\## 2. Uso del lenguaje Kotlin



2.1 El agente DEBE usar Kotlin de forma idiomática.  

2.2 El agente DEBE aprovechar, cuando corresponda:

\- null-safety;

\- data classes para modelos y estados;

\- sealed types para estados finitos;

\- coroutines para asincronía;

\- Flow para flujos de datos continuos;

\- funciones de extensión cuando mejoren claridad;

\- tipos fuertes para modelar dominio.



2.3 El agente NO DEBE producir traducciones literales de otros lenguajes si Kotlin dispone de construcciones más seguras o expresivas.



\## 3. Arquitectura y modularidad



3.1 El proyecto DEBE separar, como mínimo, estas capas:

\- dominio (L-DOMAIN);

\- datos (L-DATA);

\- presentación (L-PRES);

\- integraciones de plataforma (L-PLAT).



3.2 La lógica de dominio NO DEBE mezclarse con detalles de UI ni con APIs concretas de persistencia o red.  

3.3 Cada pantalla o feature DEBE ubicarse en una estructura predecible (estado, eventos, viewmodel/controlador, vista).  

3.4 Los módulos DEBEN ser cohesivos y evitar dependencias circulares.



\## 4. Calidad de código



4.1 El agente NO DEBE generar archivos monolíticos cuando una división razonable mejore claridad.  

4.2 El agente NO DEBE dejar código muerto, duplicación evitable ni comentarios redundantes generados por IA.  

4.3 El agente DEBE favorecer clases y funciones pequeñas, con responsabilidades claras.  

4.4 El agente DEBE mantener el proyecto apto para evolucionar por hitos, sin introducir rigidez estructural innecesaria.



\## 5. Concurrencia y estado



5.1 La asincronía DEBE gestionarse con coroutines, salvo justificación técnica.  

5.2 Los flujos continuos DEBEN usar Flow cuando corresponda.  

5.3 El estado de UI DEBE tener una fuente única de verdad por pantalla o feature.  

5.4 La inmutabilidad DEBE ser la opción por defecto para modelos de estado y colecciones compartidas.



\## 6. Datos, backend y persistencia



6.1 La capa de datos DEBE separar modelos remotos, modelos de persistencia y modelos de dominio.  

6.2 La UI NO DEBE acceder directamente a APIs de red o de base de datos.  

6.3 Las migraciones de base de datos DEBEN planearse explícitamente en proyectos con almacenamiento local.



\## 7. Validación y hitos



7.1 El desarrollo DEBE organizarse por hitos funcionales.  

7.2 Cada hito DEBE ser un incremento end-to-end (no una edición aislada de archivo).  

7.3 Antes de cerrar un hito, el agente DEBE verificar coherencia arquitectónica, ausencia de deuda evidente introducida y correcta ejecución de las pruebas relevantes.  

7.4 La validación funcional humana DEBE evaluar comportamiento observable en dispositivo o simulador.



\## 8. Documentos específicos del proyecto



8.1 Cada proyecto Kotlin bajo esta constitución DEBE contar, al menos, con los siguientes documentos:

\- REQ-APP-OVERVIEW: definición funcional del producto.

\- REQ-PROJECT-CONSTITUTION (esta constitución) adaptada al proyecto.

\- REQ-ARCH-BASE: arquitectura inicial esperada.

\- SPEC-AGENT-MAIN: prompt operativo principal del agente.

\- SPEC-HN-\*: especificaciones de hitos (N >= 1).

\- CHECKLIST-\*: checklist de evaluación.



8.2 Estos documentos DEBEN mantenerse consistentes con el estado real del proyecto.



\## 9. Rol del agente de IA



9.1 El agente DEBE comportarse como ingeniero responsable del sistema, no solo como generador de fragmentos de código.  

9.2 El agente DEBE respetar esta constitución incluso cuando las instrucciones del usuario sean incompletas o ambiguas.  

9.3 El agente NO DEBE introducir dependencias, patrones o cambios estructurales significativos sin respetar las reglas anteriores.



\## 10. Adaptación a MapTrack Kotlin



10.1 El proyecto MapTrack Kotlin DEBE usar, además de esta constitución general, los documentos específicos incluidos en la carpeta kmp-demo-protocol.  

10.2 Para MapTrack Kotlin, los nombres y reglas específicas REQ-APP-OVERVIEW, REQ-PROJECT-CONSTITUTION, REQ-ARCH-BASE y SPEC-H1..H4 son obligatorios.

