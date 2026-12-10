# MCP Core Gateway

## Descripción

Servidor MCP en TypeScript para exponer herramientas controladas que permitan consultar una biblioteca almacenada en PostgreSQL, sin dar acceso directo a la base de datos al modelo de IA.

## Objetivo principal

Definir una base de proyecto limpia para desarrollar un gateway MCP con herramientas específicas, validación de entradas y acceso de solo lectura a PostgreSQL. Esta fase prepara únicamente la estructura; no implementa el servidor ni la conexión a la base de datos.

## Tecnologías previstas

- Node.js y TypeScript.
- Model Context Protocol (MCP), con transporte stdio.
- Zod para validar configuración y parámetros de herramientas.
- dotenv para cargar configuración local.
- PostgreSQL 17 y Docker Compose para el entorno de base de datos.
- npm para la gestión del proyecto.

No se han añadido dependencias ni archivos de configuración de paquetes en esta fase.

## Arquitectura inicial

El diseño previsto separa el punto de entrada, la configuración, las herramientas MCP y los recursos de base de datos:

- `src/mcpServer.ts`: inicialización del servidor MCP y transporte stdio.
- `src/env.ts`: carga y validación centralizada de configuración.
- `src/tools/index.ts`: registro central de herramientas.
- `src/tools/healthCheck.ts`: herramienta básica de comprobación del servidor.
- `db/`: esquema, datos de ejemplo y configuración del rol PostgreSQL de solo lectura.
- `docker-compose.yml`: entorno local de PostgreSQL.
- `scripts/`: pruebas de humo y utilidades de desarrollo.

Los elementos anteriores son el diseño previsto; todavía no contienen implementación en esta carpeta.

## Estructura de carpetas

```text
.
├── .gitignore
├── .gitattributes
├── MCP-1.md
├── db/
│   └── README.md
├── scripts/
│   └── README.md
└── src/
    ├── README.md
    └── tools/
        └── README.md
```

## Estado actual del proyecto

La carpeta contiene únicamente esta documentación, los marcadores explicativos de las áreas previstas y las reglas de exclusión de Git. No hay código funcional, dependencias instaladas, archivos `.env`, configuración Docker ni conexión a PostgreSQL.

La guía `CLAUDE.md` describe componentes que figuran como implementados, pero no estaban presentes en esta carpeta vacía al iniciar esta fase. No se han reproducido ni implementado aquí.

## Próximos pasos de desarrollo

1. Acordar e inicializar la configuración mínima de Node.js y TypeScript.
2. Implementar la configuración validada y el servidor MCP con transporte stdio.
3. Registrar y probar la herramienta `health_check`.
4. Preparar PostgreSQL local con Docker Compose, esquema y rol de solo lectura.
5. Añadir la conexión real a PostgreSQL y las herramientas de consulta previstas.
6. Incorporar pruebas de tipo y pruebas de humo para cada cambio relevante.

## Reglas y convenciones de trabajo

- Responder y documentar en español.
- Mantener cambios pequeños, ordenados y verificables.
- No escribir en `stdout` salvo los mensajes JSON-RPC del transporte; enviar logs a `stderr`.
- Leer variables de entorno únicamente desde `src/env.ts`.
- Validar con Zod los parámetros de las herramientas y limitar sus valores.
- Usar consultas SQL parametrizadas; nunca concatenar entradas en SQL.
- Conectar únicamente con el rol PostgreSQL `mcp_reader`, con permisos de solo lectura.
- Mantener credenciales fuera del código y del repositorio; no subir archivos `.env`.
- No exponer SQL ni credenciales al modelo: solo herramientas MCP específicas.
- Actualizar `CLAUDE.md` cuando cambie el estado del proyecto.
