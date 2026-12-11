---
name: vibecoding-security-audit
description: Realiza una auditoría de seguridad de 16 puntos para aplicaciones creadas con IA (vibecoding), corrige vulnerabilidades críticas, prueba los arreglos y entrega un informe verificable. Úsalo cuando el usuario pida revisar la seguridad de una app, hacer un hardening antes de publicar, auditar código generado con IA o ejecutar la lista de 16 revisiones de seguridad.
---

# Auditoría de Seguridad para Apps Creadas con IA (16 Revisiones)

Revisa de forma sistemática los 16 fallos de seguridad más comunes en aplicaciones desarrolladas con IA antes de publicarlas o ponerlas en producción. El objetivo no es solo señalar problemas teóricos, sino inspeccionar el código real, corregir los fallos encontrados (cuando el usuario autorice editar), verificar que realmente quedaron resueltos y entregar un informe claro.

## Cuándo usar este skill

- Antes de desplegar o publicar una app web, API o SaaS creado con IA.
- Cuando el usuario pida "revisa la seguridad de mi app", "auditoría de seguridad", "hardening" o "verifica si alguien puede romper mi app".
- Después de agregar autenticación, pagos, panel de administración o acceso a base de datos.

## Flujo de trabajo

1. **Reconocer el proyecto:** Identifica el stack (frontend, backend, base de datos, autenticación, pasarela de pagos, archivos de configuración y despliegue).
2. **Ejecutar las 15 revisiones técnicas:** Inspecciona el código y la configuración punto por punto usando búsquedas reales sobre el repositorio; nunca asumas que algo está seguro sin verificarlo.
3. **Corregir o proponer correcciones:** Si el usuario pidió arreglar los fallos, aplica los cambios de forma segura sin romper funcionalidad. Si solo pidió una auditoría, documenta cada hallazgo con archivo y línea exacta antes de editar.
4. **Ejecutar el punto 16 (Pruebas e Informe):** Verifica cada corrección con pruebas reales (comandos, peticiones HTTP, revisión de build/bundle o tests automatizados) y entrega el informe estructurado junto con pasos simples para que el usuario pueda comprobarlo por sí mismo.

## Las 16 revisiones obligatorias

### 1. Login y autenticación (login)
- **Qué revisar:** Que las rutas y acciones privadas verifiquen sesión válida en el servidor, no solo ocultando pantallas en el frontend. Revisa manejo de expiración, cierre de sesión real y prevención de bypass de autenticación.
- **Por qué importa:** Un atacante puede llamar directamente a los endpoints del backend sin pasar por la interfaz.

### 2. Claves de API en el cliente (claves)
- **Qué revisar:** Busca claves privadas, tokens o credenciales expuestas en el código del navegador (`VITE_*`, `NEXT_PUBLIC_*`, archivos JS/TS del frontend o el bundle compilado).
- **Por qué importa:** Todo lo que llega al navegador es público y cualquiera puede verlo en DevTools. Las llamadas a APIs externas con claves privadas deben pasar por el backend.

### 3. Aislamiento en base de datos (base de datos)
- **Qué revisar:** Verifica que cada consulta filtre por el usuario autenticado (autorización por propiedad / IDOR) o use Row Level Security (RLS) bien configurado. Un usuario nunca debe poder leer, editar ni borrar registros de otro cambiando un id en la URL o en el body.
- **Por qué importa:** Es uno de los fallos más frecuentes en apps generadas con IA: las rutas confían en el userId enviado por el cliente o no comprueban propiedad del recurso.

### 4. HTTPS obligatorio (HTTPS)
- **Qué revisar:** Redirección automática de HTTP a HTTPS en producción, cabeceras de seguridad (como Strict-Transport-Security / HSTS) y ausencia de recursos o endpoints en texto plano (`http://`).
- **Por qué importa:** Sin HTTPS, sesiones, tokens y datos del usuario viajan expuestos en la red.

### 5. Contraseñas con hash seguro (hash)
- **Qué revisar:** Que ninguna contraseña se guarde en texto plano ni con hashes débiles (MD5, SHA-1, SHA-256 sin sal). Exige bcrypt, scrypt o argon2 con factor de costo adecuado, o un proveedor de autenticación gestionado.
- **Por qué importa:** Si la base de datos se filtra, contraseñas sin hash robusto comprometen de inmediato todas las cuentas.

### 6. Validación en el servidor (validación)
- **Qué revisar:** Que todos los datos de entrada (body, query, params, headers, archivos subidos) se validen en el servidor con esquemas estrictos (por ejemplo Zod, Pydantic, Joi): tipos, rangos, cantidades negativas, longitudes máximas y formatos.
- **Por qué importa:** La validación en el frontend se salta en segundos con `curl` o DevTools.

### 7. Protección contra XSS (XSS)
- **Qué revisar:** Busca inyección de HTML/JS sin sanitizar (`dangerouslySetInnerHTML`, `innerHTML`, `v-html`, plantillas sin escape, URLs `javascript:`). Verifica sanitización si realmente se admite HTML y cabeceras CSP cuando aplique.
- **Por qué importa:** Un script inyectado puede robar sesiones, ejecutar acciones en nombre de otros usuarios o alterar la interfaz.

### 8. Rutas de administración protegidas (admin)
- **Qué revisar:** Que `/admin` y sus endpoints API verifiquen autenticación **y** rol/permisos explícitos en el servidor (no solo ocultar el enlace en el menú ni confiar en un flag editable desde el cliente).
- **Por qué importa:** Ocultar una ruta no es seguridad; bots y atacantes prueban rutas administrativas comunes de inmediato.

### 9. Consultas seguras a base de datos (consultas)
- **Qué revisar:** Que todas las consultas SQL/NoSQL usen consultas parametrizadas o el ORM de forma segura, sin concatenar ni interpolar entradas del usuario en strings SQL o filtros dinámicos.
- **Por qué importa:** La concatenación directa permite inyección SQL/NoSQL para leer, modificar o borrar toda la base de datos.

### 10. Límites de tasa y abuso (límites)
- **Qué revisar:** Presencia de rate limiting en login, registro, recuperación de contraseña, endpoints costosos (IA, envío de correos, pagos) y APIs públicas, además de límites de tamaño de payload.
- **Por qué importa:** Sin límites, un atacante puede hacer fuerza bruta sobre contraseñas o disparar tu factura de APIs e infraestructura.

### 11. Cookies de sesión seguras (cookies)
- **Qué revisar:** Que las cookies de sesión/autenticación tengan HttpOnly, Secure (en producción) y SameSite (Lax o Strict según el flujo), además de expiración razonable y protección CSRF cuando corresponda.
- **Por qué importa:** Sin HttpOnly un XSS roba la sesión; sin Secure viaja por HTTP; sin SameSite facilita ataques CSRF.

### 12. Precios y lógica de negocio en el servidor (precios)
- **Qué revisar:** Que el servidor calcule siempre precios, descuentos, impuestos, totales, planes y créditos a partir de la base de datos o el catálogo oficial. Nunca confiar en price, total, amount, role o isPaid enviados desde el navegador.
- **Por qué importa:** Un usuario puede modificar el precio a $0.01 o asignarse un plan Pro desde el cliente antes de pagar.

### 13. Modo debug apagado en producción (debug)
- **Qué revisar:** Que en producción no se muestren stack traces, mensajes de error internos, consultas SQL, variables de entorno ni rutas de archivos al usuario. Devuelve mensajes genéricos al cliente y registra el detalle solo en logs internos seguros.
- **Por qué importa:** Los errores detallados revelan credenciales, estructura interna de la base de datos y vectores de ataque.

### 14. Dependencias actualizadas y auditadas (dependencias)
- **Qué revisar:** Ejecuta la auditoría del gestor de paquetes correspondiente (`npm audit`, `pnpm audit`, `pip-audit`, etc.) y revisa dependencias críticas con vulnerabilidades conocidas o paquetes abandonados.
- **Por qué importa:** Las vulnerabilidades en librerías de terceros suelen tener exploits automatizados públicos.

### 15. Secretos fuera del repositorio (secretos)
- **Qué revisar:** Verifica que `.env` esté en `.gitignore`, que no haya claves/tokens hardcodeados en el código ni en archivos de configuración versionados, y revisa si alguna vez se subió un secreto al historial de Git. Nunca imprimas el valor real de un secreto en respuestas ni logs.
- **Por qué importa:** Un secreto en Git queda expuesto aunque luego se borre en un commit posterior; si se filtró, debe rotarse.

### 16. Pruebas e informe final (prueba todo y dame un informe)
- **Qué hacer:**
  1. Comprueba cada punto con evidencia real (tests, comandos ejecutados, revisión de endpoints o build).
  2. Si aplicaste correcciones, vuelve a probar los flujos afectados para confirmar que la app sigue funcionando y que el fallo ya no es reproducible.
  3. Entrega el informe con el formato exacto definido abajo, incluyendo cómo puede verificarlo el propio usuario.

## Formato obligatorio del informe

Usa siempre esta estructura al entregar los resultados:

# Informe de Seguridad (16 Revisiones)

## Resumen ejecutivo
- Estado general: [Crítico / Con riesgos / Aprobado]
- Hallazgos críticos: X | Altos: Y | Medios/Bajos: Z | Revisados sin hallazgos: N/16

## Tabla de las 16 revisiones
| # | Área | Estado | Hallazgo / Acción realizada |
|---|------|--------|-----------------------------|
| 1 | Login y autenticación | OK / Corregido / Pendiente / N/A | ... |
... (incluir del 1 al 16)

## Detalle de hallazgos y correcciones
Para cada punto con hallazgo:
- **Riesgo:** Qué podría hacer un atacante.
- **Evidencia:** Archivo, ruta o configuración revisada.
- **Solución:** Qué se cambió (o qué se recomienda cambiar).

## Cómo comprobar tú mismo que quedó arreglado
Lista concreta de 3 a 6 pruebas simples que el usuario puede ejecutar (por ejemplo, abrir DevTools, intentar acceder a `/admin` sin sesión, probar un precio alterado en checkout o revisar la respuesta de un error).

## Reglas importantes

- **Nunca expongas valores de secretos** ni claves reales en el informe, logs o capturas; menciona solo el nombre de la variable y su ubicación.
- **No marques un punto como OK sin haberlo verificado** en el código o en ejecución. Si algo no aplica a la app (por ejemplo, no tiene checkout), márcalo explícitamente como N/A explicando por qué.
- **Prioriza hallazgos reales sobre ruido:** enfócate primero en exposición de secretos, bypass de autenticación/admin, IDOR en base de datos, manipulación de precios e inyección.