# Arquitectura de despliegue

ACE está desplegado en una máquina virtual de Azure (Ubuntu Server 24.04) con Docker Compose, y publicado con HTTPS en un nombre de dominio de Azure. Las pantallas y los operadores se conectan desde cualquier red.

```mermaid
flowchart LR
    subgraph Internet
        OP[Operadores y administradores<br/>navegador]
        PL[Players en las pantallas<br/>Windows, Electron]
    end
    subgraph VM["Máquina virtual en Azure"]
        CA[Caddy<br/>HTTPS con Let's Encrypt]
        WEB[web<br/>Laravel: panel, API y contenidos]
        REV[reverb<br/>WebSocket en tiempo real]
        WK[worker<br/>cola de tareas]
        SC[scheduler<br/>tareas periódicas]
        DB[(MariaDB 11.4)]
        ST[(Almacenamiento<br/>de contenidos)]
    end
    OP -- HTTPS 443 --> CA
    PL -- HTTPS 443 --> CA
    CA -- /app --> REV
    CA -- resto --> WEB
    WEB --> DB
    WEB --> ST
    WK --> DB
    SC --> DB
    WEB -. avisos .-> REV
```

- **Solo Caddy publica puertos** (80, que redirige a HTTPS, y 443). La aplicación, Reverb y la base de datos solo son accesibles dentro de la red interna de Docker.
- **Un solo origen:** el panel, la API del Player y el canal en tiempo real comparten el mismo dominio con HTTPS.
- **Players:** se instalan con un instalador de Windows y se emparejan escribiendo en el panel el código que muestra la pantalla. Reproducen desde su caché local, así que siguen funcionando sin conexión.
- **Acceso al servidor:** solo por SSH con clave, sin contraseña.
- **Actualizaciones:** se despliega una versión revisada de `main` y se reconstruyen los contenedores. La base de datos, los contenidos y el certificado se conservan.
