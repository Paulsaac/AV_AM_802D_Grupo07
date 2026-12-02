# Pruebas e integración continua

Resultado de la integración continua (GitHub Actions) sobre `main` en `79e9c67`, la misma versión desplegada en Azure, el 2026-12-02 (ejecución 46791198054): terminó con éxito en 1 minuto 56 segundos. El flujo se ejecuta en cada pull request y en cada integración a `main`.

| Etapa | Qué verifica | Resultado |
| --- | --- | --- |
| Estilo (Pint) | Formato del código PHP según el estándar del proyecto | 260 archivos sin observaciones |
| Pruebas | Servidor y panel (Pest) contra MariaDB 11.4, igual que en producción | 702 pruebas, 3102 verificaciones, todas aprobadas (45 s) |
| Pruebas del Player | Sincronización, caché de contenidos, reproducción, operación sin conexión, emparejamiento e instalador | 540 pruebas: 531 aprobadas, 0 fallidas y 9 omitidas |
| Pruebas del panel | Scripts del navegador: vista previa, reproducción y monitoreo | 55 pruebas, todas aprobadas |
| Integración de API y Player | El Player real contra la API real de Laravel: sincronización, descargas, cambios y pérdida de conexión | 4 pruebas, todas aprobadas |

Las 9 pruebas omitidas del Player necesitan Electron y Windows, que el servidor de integración continua no tiene. Se ejecutan en los equipos de desarrollo y en la etapa de integración de API y Player.

## Qué cubren las pruebas del servidor

Las pruebas están escritas por comportamiento: cada una describe lo que el sistema debe hacer. Algunos ejemplos de la suite:

- La API del Player: latido, programación vigente, descarga de contenidos con reanudación y rechazo de tokens revocados.
- El emparejamiento de pantallas por código: códigos vencidos, reemplazo del token y pantallas dadas de baja antes de completar el emparejamiento.
- Permisos: un operador solo ve y administra las locaciones que tiene asignadas.
- Reglas de baja: una locación con playlists, contenidos o sectores no se puede eliminar; dar de baja una pantalla cierra sus incidencias.
- Monitoreo: conexión, sincronización, reproducción, almacenamiento, desfase de reloj e incidencias.
- Carga de contenidos: formatos admitidos, archivos disfrazados o demasiado grandes y cargas de varios archivos.
- Conciliación de los cambios hechos en el Player sin conexión.

El repositorio de código es privado. Esta evidencia resume los resultados; el detalle de cada ejecución queda en GitHub Actions.
