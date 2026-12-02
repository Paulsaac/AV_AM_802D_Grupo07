# Estructura del repositorio de código

Organización del repositorio privado `ace-plataforma` en `79e9c67`. Contiene el servidor, el panel de administración y el Player en un solo repositorio.

```
ace-plataforma/
├── app/                 Servidor Laravel 13
│   ├── Filament/        Panel de administración (Filament 5)
│   │   ├── Actions/     Acciones compartidas del panel
│   │   ├── Resources/   Locaciones, Pantallas, Contenidos, Playlists, Programaciones,
│   │   │                Incidencias, Cambios locales y Usuarios
│   │   ├── Pages/       Inicio y Monitoreo
│   │   ├── Support/     Componentes compartidos del panel
│   │   └── Widgets/     Indicadores del inicio y resumen de pantallas
│   ├── Http/            API del Player: controladores, validación y autenticación
│   ├── Models/          Modelos del dominio y sus reglas
│   ├── Services/        Lógica de negocio: programación, monitoreo, emparejamiento,
│   │                    telemetría, carga de contenidos y conciliación
│   ├── Jobs/            Tareas en segundo plano (cola)
│   ├── Realtime/        Avisos en tiempo real a pantallas y panel (Reverb)
│   └── Observers/       Reacciones a cambios del dominio
├── database/
│   ├── migrations/      25 migraciones que construyen el esquema
│   ├── factories/       Datos de prueba generados
│   └── seeders/
├── player/              Player de pantallas (Electron)
│   ├── src/             Sincronización, caché, reproducción y operación local
│   ├── installer/       Instalador de Windows
│   └── tests/           Pruebas del Player
├── resources/views/     Vistas del panel
├── public/              Estilos y scripts del panel
├── tests/
│   ├── Feature/         Pruebas de comportamiento del servidor y del panel
│   ├── Unit/            Pruebas unitarias
│   ├── Frontend/        Pruebas de los scripts del navegador
│   └── Deployment/      Pruebas de la receta de despliegue
├── docker/              Imágenes y configuración de Docker (app, Caddy, MariaDB)
├── docs/                Despliegue en la nube y recuperación del entorno
├── scripts/             Preparación del entorno y respaldos
└── .github/workflows/   Integración continua
```

En cifras: 125 archivos PHP en `app/`, 25 migraciones, 61 archivos de pruebas del servidor y 36 módulos del Player.
