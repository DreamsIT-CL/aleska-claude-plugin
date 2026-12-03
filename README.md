# ALESKAData para Claude

Consulta proyectos, equipos, inspecciones, mediciones TML, RER y reportes
autorizados de ALESKAData desde Claude. El plugin es
cliente del servidor MCP remoto con
OAuth contra ALESKA Identity; las herramientas y las vistas interactivas viven
en el servidor, no en este repositorio.

## Estructura

```text
.
├── .claude-plugin/
│   ├── icon.png            Icono de ALESKAData
│   ├── marketplace.json    Catálogo que apunta al plugin en la raíz
│   └── plugin.json         Nombre, versión y metadatos del plugin
├── skills/aleskadata/
│   └── SKILL.md            Instrucciones para consultar ALESKAData desde Claude
├── .gitignore              Archivos y carpetas que Git debe ignorar
├── .mcp.json               Conexión al servidor MCP y configuración de OAuth
└── README.md               Descripción del plugin y guía de instalación
```

## Instalar en Claude Code

Desde la carpeta del repositorio, ejecuta:

```sh
claude plugin marketplace add .
claude plugin install aleskadata@aleskadata-plugins
```

Abre `/mcp` en Claude Code, selecciona ALESKAData e inicia sesión. Luego elige tu proyecto y pide, por ejemplo, «Muéstrame los equipos planificados».
