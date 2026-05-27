\# REQ-ARCH-BASE



\## REQ-ARCH-FLOWS

La arquitectura DEBE soportar dos dominios principales:

\- AUT: autenticación y sesión.

\- MAP: mapa, permisos de ubicación y tracking.



\## REQ-ARCH-LAYERS

El código DEBE organizarse al menos en estas capas lógicas:

\- L-DOMAIN: casos de uso, modelos de dominio, contratos de repositorio.

\- L-DATA: implementaciones de repositorios, acceso a red/BD, proveedores externos.

\- L-PRES: view models, estados de pantalla, eventos, navegación.

\- L-PLAT: integraciones de plataforma (Credential Manager, Google Sign-In, permisos, SDK de mapas).



\## REQ-ARCH-SCREENS

\- SCR-LOGIN DEBE vivir en L-PRES y consumir casos de uso de AUT.

\- SCR-MAP DEBE vivir en L-PRES y consumir casos de uso de MAP.



\## REQ-ARCH-COMPONENTS

La arquitectura DEBE incluir como mínimo:

\- AUT-USECASES (login con Google, logout, restaurar sesión);

\- AUT-SESSION-MANAGER;

\- MAP-PERMISSIONS-HANDLER;

\- MAP-LOCATION-PROVIDER;

\- MAP-TRACKING-CONTROLLER;

\- VIEWMODELS para SCR-LOGIN y SCR-MAP.



\## REQ-ARCH-EXTENSIBILITY

La arquitectura DEBE permitir agregar posteriormente:

\- persistencia de historial;

\- sincronización;

\- más pantallas;

\- mayor complejidad de dominio;

SIN reescritura completa.

