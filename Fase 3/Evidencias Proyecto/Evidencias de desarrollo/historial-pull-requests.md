# Historial de pull requests

El desarrollo de ACE se organizó en dos repositorios privados de GitHub. Los cambios llegan a la rama `main` mediante pull requests, en general asociadas a una tarea del plan de trabajo (T-xxx). Este historial se obtuvo con `gh pr list` el 2026-12-02.

| Repositorio | Contenido | Pull requests | Integradas | Período | Por integrante |
| --- | --- | --- | --- | --- | --- |
| `ace-plataforma` | Código: servidor, panel, Player y despliegue | 56 | 54 | 2026-09-29 a 2026-12-02 | Tomás Escalante: 48, Matías Salas: 5, Paulo Loyola: 3 |
| `ACE` | Documentación: plan de trabajo, tareas, reportes de ejecución y revisión, y entregas | 59 | 52 | 2026-10-14 a 2026-11-29 | Tomás Escalante: 37, Matías Salas: 18, Paulo Loyola: 4 |

## Cómo se trabajó

- Cada tarea se ejecuta en una rama propia y llega a `main` por pull request. En `ace-plataforma`, salvo el commit inicial y un commit del 4 de octubre, todos los cambios llegaron a `main` por pull request.
- En `ace-plataforma`, cada pull request ejecuta la integración continua «Pruebas y estilo»: la suite completa contra MariaDB, el estilo con Pint y las pruebas del Player y del panel. El CI se incorporó el 5 de octubre: las pull requests 1 a 4 son anteriores. Desde entonces, 51 pull requests tienen la verificación aprobada y una, la 7, se integró con el CI fallido. Ver [pruebas e integración continua](pruebas-e-integracion-continua.md).
- GitGuardian revisa en cada pull request que no se suban secretos.
- La revisión de cada cambio y sus decisiones se registran en un reporte (R-xxx) del repositorio `ACE`, enlazado a la tarea.

## `ace-plataforma`

| N.° | Creada | Integrada | Autor | Título | CI |
| --- | --- | --- | --- | --- | --- |
| 1 | 2026-09-29 | 2026-09-29 | Tomás Escalante | chore: arranque técnico del proyecto (T-027) | sin CI |
| 2 | 2026-09-29 | 2026-09-30 | Tomás Escalante | feat: esquema de base de datos, modelos y pruebas de integridad (T-029) | sin CI |
| 3 | 2026-09-30 | 2026-09-30 | Tomás Escalante | feat: API del Player para latido, manifest y descarga de medios (T-030) | sin CI |
| 4 | 2026-09-30 | 2026-09-30 | Tomás Escalante | feat: panel administrativo para el recorrido del Hito 2 (T-031) | sin CI |
| 5 | 2026-10-05 | 2026-10-05 | Tomás Escalante | fix: correcciones de la revisión R-026 del panel (T-035) | aprobado |
| 6 | 2026-10-05 | 2026-10-05 | Tomás Escalante | feat: nombres de sector únicos por locación y dimensiones de los medios | aprobado |
| 7 | 2026-10-05 | 2026-10-05 | Tomás Escalante | ci: pruebas contra MariaDB y Pint en cada pull request | falló |
| 8 | 2026-10-09 | 2026-10-09 | Tomás Escalante | feat: Player del Hito 2 con sincronización, reproducción y correcciones de integración (T-038 a T-041) | aprobado |
| 9 | 2026-10-12 | 2026-10-12 | Tomás Escalante | fix: seguridad y recuperación del Player para Hito 2 (T-043 a T-048) | aprobado |
| 10 | 2026-10-14 | 2026-10-16 | Paulo Loyola | Aclarar estados del panel y consolidar identidades de Git | aprobado |
| 11 | 2026-10-16 | 2026-10-16 | Tomás Escalante | Nombrar los contadores de Inicio por conexión y vigencia | aprobado |
| 12 | 2026-10-16 | 2026-10-16 | Matías Salas | docs: Actualizar README con especificacion de producto, roles, metodologia y player electron (T-058) | aprobado |
| 13 | 2026-10-21 | 2026-10-21 | Tomás Escalante | docs(agentes): enlazar el harness de ACE y alinear el README | aprobado |
| 14 | 2026-11-04 | 2026-11-09 | Tomás Escalante | feat(player): servicio de edición local sin internet (T-067) | aprobado |
| 15 | 2026-11-04 | 2026-11-09 | Tomás Escalante | feat(player): conciliación resolución administrativa y continuidad local (T-069) | aprobado |
| 17 | 2026-11-05 | 2026-11-09 | Tomás Escalante | feat(player): panel local con edición de playlists y programación (T-068) | aprobado |
| 18 | 2026-11-05 | 2026-11-10 | Matías Salas | feat(player): instrumentar telemetría operativa y reporte de fallos (T-073) | aprobado |
| 23 | 2026-11-10 | 2026-11-11 | Tomás Escalante | feat(monitoring): receive telemetry and bound screen incidents | aprobado |
| 25 | 2026-11-10 | 2026-11-11 | Tomás Escalante | feat(realtime): add private channels and live authorization | aprobado |
| 26 | 2026-11-11 | 2026-11-11 | Matías Salas | feat(player): integrar realtime Reverb WebSocket con recuperación HTTP (T-072) | aprobado |
| 27 | 2026-11-11 | 2026-11-11 | Tomás Escalante | fix(monitoring): keep reported playback current between heartbeats | aprobado |
| 28 | 2026-11-12 | cerrada sin integrar | Matías Salas | feat(player): agregar script de arranque supervisado para evaluacion (T-077) | aprobado |
| 29 | 2026-11-13 | 2026-11-16 | Paulo Loyola | T-075: panel de monitoreo en tiempo real e incidencias | aprobado |
| 30 | 2026-11-16 | 2026-11-16 | Tomás Escalante | feat(deploy): instalación Docker de evaluación del backend (T-061) | aprobado |
| 31 | 2026-11-16 | 2026-11-16 | Tomás Escalante | fix(monitoring): el operador resuelve incidencias y menos consultas por tarjeta (T-075) | aprobado |
| 32 | 2026-11-16 | 2026-11-16 | Tomás Escalante | test(realtime): verify realtime and monitoring end to end on Docker (T-076) | aprobado |
| 34 | 2026-11-16 | 2026-11-19 | Tomás Escalante | fix(eval): corregir arranque, HTTPS y recuperación de T077 | aprobado |
| 36 | 2026-11-16 | 2026-11-19 | Tomás Escalante | docs(t080): alinear README con transporte y monitoreo integrados | aprobado |
| 37 | 2026-11-17 | 2026-11-18 | Paulo Loyola | Mejorar interfaz del panel, vincular carpetas y admitir WebP estático | aprobado |
| 39 | 2026-11-18 | 2026-11-18 | Tomás Escalante | feat(panel): aplicar refinamientos UI aprobados sobre la entrega de Paulo | aprobado |
| 41 | 2026-11-18 | 2026-11-18 | Tomás Escalante | fix(playlist): hacer visible la indicación de arrastre de filas | aprobado |
| 43 | 2026-11-18 | 2026-11-18 | Tomás Escalante | feat(panel): reorganizar Monitoreo y simplificar Medios y Playlists | aprobado |
| 44 | 2026-11-19 | 2026-11-19 | Tomás Escalante | feat(panel): tablas más compactas, cambios locales comparables y nombre obligatorio en programaciones | aprobado |
| 45 | 2026-11-19 | 2026-11-26 | Tomás Escalante | fix(telemetry): aceptar latidos que informan una reproducción obsoleta | aprobado |
| 46 | 2026-11-25 | 2026-11-26 | Tomás Escalante | feat(player): conectar pantallas con un código de emparejamiento | aprobado |
| 47 | 2026-11-25 | 2026-11-26 | Tomás Escalante | feat(player): instalador de Windows del Player (T-094) | aprobado |
| 48 | 2026-11-25 | cerrada sin integrar | Matías Salas | feat(docker): servicio de túnel tunnelto y forzado de esquema HTTPS para despliegue remoto | aprobado |
| 49 | 2026-11-26 | 2026-11-26 | Tomás Escalante | feat(docker): receta de despliegue en la nube con Caddy y TLS (T-096) | aprobado |
| 50 | 2026-11-26 | 2026-11-26 | Tomás Escalante | fix: correcciones de la prueba en la nube (T-096) | aprobado |
| 51 | 2026-11-26 | 2026-11-26 | Tomás Escalante | feat: ajustes del panel y nueva carga de contenidos (T-098) | aprobado |
| 52 | 2026-11-27 | 2026-11-27 | Tomás Escalante | fix: cerrar las incidencias de reproducción según su origen (T-099) | aprobado |
| 53 | 2026-11-27 | 2026-11-27 | Tomás Escalante | feat: muro de pantallas con vista previa (T-100) y cierre de incidencias al deshabilitar (T-101) | aprobado |
| 54 | 2026-11-27 | 2026-11-28 | Tomás Escalante | feat: separar Pantallas y Monitoreo por la pregunta que responde cada una (T-102) | aprobado |
| 55 | 2026-11-28 | 2026-11-28 | Tomás Escalante | fix: ajustar la vista previa de contenidos y permitir adelantar el video (T-106) | aprobado |
| 56 | 2026-11-28 | 2026-11-28 | Tomás Escalante | fix: mostrar una miniatura representativa de los videos en Contenidos (T-106) | aprobado |
| 57 | 2026-11-28 | 2026-11-28 | Tomás Escalante | style: redondear las miniaturas de Contenidos (T-106) | aprobado |
| 58 | 2026-11-29 | 2026-11-29 | Tomás Escalante | fix(security): harden the server and the Player before the defense (T-107) | aprobado |
| 59 | 2026-11-29 | 2026-11-29 | Tomás Escalante | T-108: miniaturas fijas, tarjetas de Pantallas en vivo y carga del panel | aprobado |
| 60 | 2026-11-29 | 2026-11-29 | Tomás Escalante | fix: la vista previa de pantallas deja de trabar el panel al cerrarse | aprobado |
| 61 | 2026-11-30 | 2026-12-01 | Tomás Escalante | fix: correcciones de la revisión externa de T-108 | aprobado |
| 62 | 2026-11-30 | 2026-11-30 | Tomás Escalante | fix(panel): revisión de CSS antes de la defensa | aprobado |
| 63 | 2026-11-30 | 2026-11-30 | Tomás Escalante | refactor(panel): orden del CSS y limpieza después de la defensa | aprobado |
| 65 | 2026-11-30 | 2026-11-30 | Tomás Escalante | fix(pantallas): sacar el scroll extra de la vista previa | aprobado |
| 67 | 2026-11-30 | 2026-12-01 | Tomás Escalante | fix(panel-local): conservar borradores al recuperar la conexión | aprobado |
| 69 | 2026-12-01 | 2026-12-01 | Tomás Escalante | feat(panel-local): preparar la versión de prueba para el equipo | aprobado |
| 71 | 2026-12-02 | 2026-12-02 | Tomás Escalante | feat(panel): guiar el primer uso y unificar acciones principales | aprobado |

## `ACE`

| N.° | Creada | Integrada | Autor | Título |
| --- | --- | --- | --- | --- |
| 1 | 2026-10-14 | 2026-10-16 | Paulo Loyola | Entrega 2: informe de avance, evidencias y revisión contra la rúbrica |
| 2 | 2026-10-16 | 2026-10-16 | Matías Salas | docs(t-056): resolver observaciones de revision de equipo en diagramas UML y RNF |
| 3 | 2026-10-16 | 2026-10-16 | Matías Salas | docs(calidad): Consolidar plan de pruebas y evidencias de calidad (T-057, R-040) |
| 4 | 2026-10-16 | 2026-10-16 | Tomás Escalante | docs(entrega-2): consolidar informe, diarios, retrospectiva y presentación de avance |
| 5 | 2026-10-16 | 2026-10-16 | Matías Salas | docs(despliegue): Actualizar READMEs y publicar manual tecnico de despliegue (T-058, R-043) |
| 6 | 2026-10-16 | 2026-10-21 | Matías Salas | docs(entrega-2): Validar textos individuales y formalizar cierre de T-060 |
| 7 | 2026-10-28 | 2026-10-28 | Tomás Escalante | docs(e004): integrar planificación final y cierre de t-062 |
| 8 | 2026-11-02 | 2026-11-02 | Tomás Escalante | docs(e004): incorporar material de fase 3 en t-042 y t-064 |
| 9 | 2026-11-02 | 2026-11-04 | Tomás Escalante | docs(e004): proponer diseño de operación local y asumir t-065 |
| 10 | 2026-11-02 | 2026-11-04 | Tomás Escalante | docs(e004): decidir franjas que cruzan medianoche en t-032 |
| 11 | 2026-11-03 | 2026-11-10 | Matías Salas | docs(t-070): corregir contrato de telemetría y monitoreo (R-056) |
| 12 | 2026-11-04 | 2026-11-09 | Tomás Escalante | docs(t-067): publicar entrega revisiones y correcciones del servicio local |
| 13 | 2026-11-04 | 2026-11-09 | Tomás Escalante | docs(t-069): publicar entrega y evidencia de conciliación local |
| 15 | 2026-11-05 | 2026-11-09 | Tomás Escalante | docs(local): entrega y evidencia del panel local (T-068) |
| 16 | 2026-11-05 | 2026-11-11 | Matías Salas | docs(duoc): auditoría de rúbricas y checklist de entrega final Fase 2 (T-064) |
| 17 | 2026-11-05 | 2026-11-11 | Matías Salas | docs(lumina): validar operación local con el cliente y definir hoja de ruta (T-065, R-054) |
| 18 | 2026-11-05 | 2026-11-10 | Matías Salas | docs(t-073): entrega y reporte R-055 de instrumentación de telemetría del Player |
| 19 | 2026-11-05 | cerrada sin integrar | Matías Salas | docs(t-074): propuesta técnica de backend para recepción de telemetría e incidencias |
| 20 | 2026-11-05 | 2026-11-11 | Matías Salas | docs(t-075): especificación canónica y snippets del panel de monitoreo en Filament |
| 26 | 2026-11-10 | 2026-11-11 | Tomás Escalante | docs(t-074): integrate reviewed telemetry backend and closure |
| 28 | 2026-11-10 | 2026-11-11 | Tomás Escalante | docs(t-071): integrate reviewed private transport and closure |
| 29 | 2026-11-11 | 2026-11-11 | Matías Salas | docs(t-072): registrar reporte R-059 de integración de WebSockets en el Player |
| 30 | 2026-11-11 | 2026-11-11 | Matías Salas | docs(t-033): formalizar reporte R-060 de formatos y tamaño máximo de medios |
| 31 | 2026-11-11 | 2026-11-11 | Matías Salas | docs(t-085): formalizar reporte R-061 de aportes individuales de Matías para el cierre |
| 32 | 2026-11-11 | 2026-11-11 | Tomás Escalante | docs: actualizar estado del ecosistema y cerrar T-033 |
| 33 | 2026-11-12 | cerrada sin integrar | Matías Salas | docs(t-076): verificar integración de WebSockets y monitoreo de punta a punta (R-062) |
| 34 | 2026-11-12 | cerrada sin integrar | Matías Salas | docs(t-077): documentar despliegue remoto con túnel TLS y aprovisionamiento Windows (R-063) |
| 35 | 2026-11-12 | cerrada sin integrar | Matías Salas | docs(e004): verificar E2E, documentar despliegue remoto y certificar pruebas finales de versión candidata (T-076, T-077, T-078) |
| 36 | 2026-11-13 | 2026-11-16 | Paulo Loyola | T-075: reporte del panel de monitoreo y evidencias para revisión |
| 37 | 2026-11-16 | 2026-11-16 | Tomás Escalante | docs(t-061): registrar la revisión y la integración de la receta Docker |
| 38 | 2026-11-16 | 2026-11-16 | Tomás Escalante | docs(t-075): cerrar el panel de monitoreo con su revisión e integración |
| 39 | 2026-11-16 | 2026-11-16 | Tomás Escalante | docs(t-076): repetir la verificación de punta a punta sobre Docker |
| 41 | 2026-11-16 | 2026-11-19 | Tomás Escalante | docs(t077): registrar correcciones propias y pedir validaciones pendientes |
| 43 | 2026-11-16 | 2026-11-19 | Tomás Escalante | docs(t066,t080): consolidar contratos y documentación técnica de E-004 |
| 45 | 2026-11-17 | 2026-11-19 | Tomás Escalante | docs(t084): aportes individuales de Tomás validados para el cierre |
| 46 | 2026-11-17 | 2026-11-18 | Paulo Loyola | Documentar mejoras del panel y preparar manual de usuario con capturas actuales |
| 48 | 2026-11-18 | 2026-11-18 | Tomás Escalante | docs(panel): documentar refinamiento UI y conciliar entrega de Paulo |
| 49 | 2026-11-18 | 2026-11-18 | Tomás Escalante | docs(panel): registrar integración y cierre técnico de T091 |
| 51 | 2026-11-18 | abierta | Tomás Escalante | docs(frontend): conservar recorrido pausado y comparar barra y Pantallas |
| 52 | 2026-11-19 | 2026-11-26 | Tomás Escalante | docs(t-092): registrar el arreglo del latido con reproducción obsoleta |
| 53 | 2026-11-19 | 2026-11-20 | Matías Salas | docs(e-004): cierre tecnico de T-077, T-078, validacion de T-085 y registro de T-079 |
| 54 | 2026-11-20 | 2026-11-28 | Paulo Loyola | docs(t081,t082): actualizar informe final, manual y evidencias de Paulo |
| 55 | 2026-11-21 | 2026-11-25 | Matías Salas | docs(t-087): registrar entrega final y presentacion de fase 2 en R-075 |
| 56 | 2026-11-25 | 2026-11-26 | Tomás Escalante | docs(e-005): abrir la etapa de la defensa de Fase 3 y crear T-093 |
| 57 | 2026-11-25 | 2026-11-26 | Tomás Escalante | docs(t-093): registrar el emparejamiento de pantallas por código |
| 58 | 2026-11-25 | 2026-11-25 | Tomás Escalante | docs(duoc): quitar nombres de agentes de los aportes individuales |
| 59 | 2026-11-25 | 2026-11-26 | Tomás Escalante | docs(t-094): registrar el instalador de Windows del Player |
| 60 | 2026-11-26 | 2026-11-26 | Tomás Escalante | docs(t-096): despliegue del servidor en la nube |
| 61 | 2026-11-26 | 2026-11-26 | Tomás Escalante | docs(t-098): ajustes del panel tras la prueba en la nube |
| 62 | 2026-11-27 | 2026-11-27 | Tomás Escalante | docs(t-099): cerrar incidencias de reproducción según su origen |
| 63 | 2026-11-27 | 2026-11-27 | Tomás Escalante | docs(t-099): cerrar tarea tras comprobar con una pantalla real |
| 64 | 2026-11-27 | 2026-11-27 | Tomás Escalante | docs(t-100): registrar muro de pantallas y cierre de incidencias al deshabilitar (T-101) |
| 65 | 2026-11-28 | 2026-11-28 | Tomás Escalante | docs(t-102): cerrar T-102 tras integrar la PR #54 |
| 66 | 2026-11-28 | 2026-11-28 | Tomás Escalante | docs(t-102): registrar el despliegue en Azure y crear T-103 |
| 67 | 2026-11-28 | 2026-11-28 | Tomás Escalante | docs(t-082): integrar el informe, el manual y las evidencias de Paulo |
| 68 | 2026-11-28 | abierta | Tomás Escalante | docs(t-105): actualizar el manual de usuario al panel en Azure |
| 69 | 2026-11-28 | 2026-11-28 | Tomás Escalante | docs(t-106): ajustar la vista previa y las miniaturas de contenidos |
| 70 | 2026-11-29 | 2026-11-29 | Tomás Escalante | T-107: endurecer la seguridad del servidor y del Player |
| 71 | 2026-11-29 | abierta | Tomás Escalante | T-108: optimizar miniaturas, muro de Pantallas y carga del panel |
