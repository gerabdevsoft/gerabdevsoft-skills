# gerabdevsoft-security-audit

Skill de auditoría de seguridad en 16 puntos para aplicaciones creadas con IA (*vibecoding*). Inspecciona el código real de tu proyecto, detecta las vulnerabilidades más comunes antes de salir a producción, ayuda a corregirlas, prueba los arreglos y entrega un informe verificable.

Desarrollado por **gerabdevsoft**.

## ¿Qué revisa este skill?

| # | Área | Qué verifica |
|---|------|--------------|
| 1 | **Login** | Validación de sesión en el servidor y prevención de bypass de autenticación |
| 2 | **Claves de API** | Ausencia de claves privadas en el frontend o en el bundle del navegador |
| 3 | **Base de datos** | Aislamiento de datos entre usuarios (propiedad de recursos / IDOR / RLS) |
| 4 | **HTTPS** | Redirección forzada a HTTPS y cabeceras de seguridad (HSTS) |
| 5 | **Hash de contraseñas** | Uso de `bcrypt`, `scrypt` o `argon2` en lugar de texto plano o hashes débiles |
| 6 | **Validación** | Validación estricta de todas las entradas en el servidor |
| 7 | **XSS** | Prevención de inyección de HTML/JS sin sanitizar |
| 8 | **Rutas /admin** | Protección real por sesión y rol en el servidor, no solo ocultas en el menú |
| 9 | **Consultas** | Consultas parametrizadas o uso seguro del ORM contra inyección SQL/NoSQL |
| 10 | **Límites** | Rate limiting en login, pagos, endpoints de IA y tamaño máximo de payload |
| 11 | **Cookies** | Flags `HttpOnly`, `Secure` y `SameSite` en cookies de sesión |
| 12 | **Precios** | Cálculo de precios, totales, descuentos y planes exclusivamente en el servidor |
| 13 | **Debug** | Stack traces, consultas y errores internos desactivados en producción |
| 14 | **Dependencias** | Auditoría de paquetes con vulnerabilidades conocidas (`npm audit`, `pip-audit`, etc.) |
| 15 | **Secretos** | `.env` en `.gitignore`, sin credenciales hardcodeadas ni filtradas en Git |
| 16 | **Pruebas e informe** | Verificación práctica de los arreglos e informe final con pasos para comprobarlo |

## Instalación

### Opción 1: Instalación rápida con CLI de skills

```bash
npx skills add gerabdevsoft/gerabdevsoft-security-audit
```

### Opción 2: Instalación manual en tu proyecto (Replit, Codex, Cursor, etc.)

```bash
git clone https://github.com/gerabdevsoft/gerabdevsoft-security-audit.git .agents/skills/gerabdevsoft-security-audit
```

### Opción 3: Instalación manual para Claude Code

```bash
git clone https://github.com/gerabdevsoft/gerabdevsoft-security-audit.git .claude/skills/gerabdevsoft-security-audit
```

> Si prefieres instalarlo de forma global en tu máquina, clónalo dentro de `~/.agents/skills/gerabdevsoft-security-audit` o `~/.claude/skills/gerabdevsoft-security-audit`.

## Ejemplos de uso

Una vez instalado, el agente cargará el skill automáticamente cuando le pidas revisar la seguridad de tu app.

### Ejemplo 1: Auditoría completa antes de publicar (solo lectura)

```text
Ejecuta gerabdevsoft-security-audit en este proyecto y dame el informe de las 16 revisiones sin modificar archivos todavía.
```

### Ejemplo 2: Auditar, corregir y probar

```text
Usa gerabdevsoft-security-audit para revisar mi app, corrige los fallos críticos que encuentres, vuelve a probar todo y dame el informe con los pasos para verificarlo yo mismo.
```

### Ejemplo 3: Revisión enfocada tras agregar pagos o panel de administración

```text
Acabo de agregar el checkout con Stripe y la ruta /admin. Aplica gerabdevsoft-security-audit para verificar que nadie pueda alterar precios ni entrar sin permisos.
```

## Ejemplo de salida esperada

Al finalizar, el agente entrega un informe estructurado como este:

```markdown
# Informe de Seguridad (16 Revisiones)

## Resumen ejecutivo
- Estado general: Con riesgos (corregidos 3 críticos)
- Hallazgos críticos: 3 | Altos: 2 | Medios/Bajos: 1 | Revisados sin hallazgos: 10/16

## Tabla de las 16 revisiones
| # | Área | Estado | Hallazgo / Acción realizada |
|---|------|--------|-----------------------------|
| 1 | Login y autenticación | OK | Middleware verifica sesión en todas las rutas privadas |
| 2 | Claves de API | Corregido | Se movió la clave privada de OpenAI del frontend al backend |
| 3 | Base de datos | Corregido | Se añadió filtro por userId autenticado en GET /api/orders/:id |

## Cómo comprobar tú mismo que quedó arreglado
1. Abre DevTools > Sources y busca el prefijo de tu API key: no debe aparecer en el bundle.
2. Intenta abrir /admin en una ventana de incógnito: debe redirigir a login o devolver 401/403.
3. En el checkout, modifica el campo price desde la pestaña Network: el servidor debe ignorarlo y cobrar el precio real del catálogo.
```

## Estructura del repositorio

```text
gerabdevsoft-security-audit/
├── SKILL.md
└── README.md
```

## Autor

Creado por **gerabdevsoft**.

## Licencia

MIT
