# Xtreme Bike Studio Pro Multi-Sala — Informe de análisis y hardening

Fecha: 2026-12-16
Archivo principal: `XtremeBike_Control_Pro.html`
Respaldo del original: `XtremeBike_Control_Pro.original.html`

## 1. Resumen ejecutivo

La aplicación es una herramienta de gestión integral para un estudio de ciclismo indoor
multi-sala: sedes, participantes, paquetes, horarios, instructores, alquiler de salas y
eventos con anticipos/abonos. Es un **single-file HTML** que ejecuta SQLite compilado a
WebAssembly (`sql.js`) y persiste el binario en IndexedDB.

El código original era funcional pero tenía **problemas críticos de seguridad** (XSS
generalizado, SQL construido por concatenación, claves foráneas desactivadas, CDN sin
verificación de integridad) y **brechas de robustez** (sin manejo de errores, sin
confirmaciones coherentes, persistencia silenciosa, fechas UTC, etc.).

Se realizó una reescritura completa de la capa de aplicación conservando el diseño visual
y la compatibilidad de "abrir el HTML y funciona" (sin servidor ni build).

## 2. Hallazgos y correcciones

| # | Hallazgo | Severidad | Corrección aplicada |
|---|----------|-----------|---------------------|
| 1 | **XSS stored**: todos los `innerHTML` interpolaban datos de la BD sin escapar (`nombre`, `descripcion`, `correo`, etc.). También en atributos `value="..."`. | Crítica | Función central `esc()` aplicada a **todo** valor dinámico, tanto en texto como en atributos. Verificado en navegador con payload `<img src=x onerror=...>`: se muestra como texto, no se ejecuta. |
| 2 | **Inyección SQL** por concatenación de `sala_id` en cláusulas `WHERE` y nombre de tabla en `deleteRecord`. | Alta | Consultas 100% parametrizadas (`?` + `bind`). El nombre de tabla se valida contra una lista blanca. |
| 3 | **Foreign keys desactivadas** en sql.js → `ON DELETE CASCADE/SET NULL` no funcionaban; huérfanos. | Alta | `PRAGMA foreign_keys = ON` al crear, migrar, importar y arrancar. Cascada verificada con prueba real. |
| 4 | **CDN sin SRI** para `sql-wasm.js` (riesgo de cadena de suministro). | Alta | `integrity="sha384-…"`, `crossorigin="anonymous"`, `referrerpolicy="no-referrer"`. Hash calculado del artefacto real. |
| 5 | Sin CSP. | Media | CSP con `default-src`, `script-src`, `connect-src`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`. |
| 6 | **Importación sin validar**: cualquier archivo se abría como BD y reemplazaba los datos. | Alta | Validación de extensión, tamaño (≤50 MB), esquema mínimo y confirmación explícita; copia automática previa en IndexedDB. |
| 7 | Persistencia a IndexedDB sin control de errores ni confirmación de escritura. | Alta | `oncomplete`/`onerror` controlados, indicador "Guardado hh:mm" y aviso al usuario. |
| 8 | Sin manejo global de errores: fallos silenciosos o pantalla en blanco. | Media | `window.error` + `unhandledrejection`, pantalla de arranque con mensaje y botón de reintento. |
| 9 | `confirm()` nativo para borrados, sin explicar consecuencias. | Media | Diálogo accesible (`role=alertdialog`), cierre con Esc/backdrop, advertencias de cascade por entidad. |
| 10 | `descontarClase` usaba un valor obtenido en el render (condición de carrera). | Media | Actualización atómica `MAX(0, clases_restantes - 1)` + `CHECK (clases_restantes >= 0)`. |
| 11 | "Próximos eventos" mostraba también eventos pasados. | Baja | Filtro `fecha >= hoy` en hora local. |
| 12 | `new Date().toISOString()` para fecha actual → desfase de un día en zonas UTC-4. | Baja | `todayISO()` con corrección de `getTimezoneOffset()`. |
| 13 | Sin validación de formularios más allá de `required`. | Media | `maxlength`, `min/max`, `type=email/tel`, validador `must()` y reglas cruzadas (fin > inicio, anticipo ≤ total, montos ≥ 0). |
| 14 | Sin trazabilidad de cambios financieros. | Media | Tabla `audit_log` + tarjeta "Actividad Reciente" + exportación CSV de bitácora. |
| 15 | Sin exportación legible de datos. | Baja | CSV de participantes y de bitácora con BOM UTF-8 y escape de comillas. |
| 16 | Sin accesibilidad básica en modales. | Media | `aria-label`, `for` en todos los labels, `role=dialog/alertdialog`, foco automático, cierre con Esc, foco visible, `prefers-reduced-motion`. |
| 17 | Desbordamiento horizontal de 15 px por uso de `100vw` con scrollbar vertical. | Baja | Layout flex con `min-width:0`, sin `max-width:100vw`. |
| 18 | Inicialización repetida de `initSqlJs` (arranque e importación). | Baja | Promesa cacheada en `getSQL()`. |
| 19 | Código sin organizar (todo inline, sin constantes ni helpers). | Media | Secciones numeradas, configuración centralizada en `CFG`, helpers de UI/DB/validación. |

## 3. Funcionalidad añadida

- Gráfico de barras de ingresos por sede (CSS puro, sin dependencias).
- Bitácora de auditoría visible y exportable.
- Reactivación de salas desactivadas.
- Indicador de última escritura guardada.
- Atajo `Ctrl/Cmd + S` para exportar la base de datos.
- Importación con copia de seguridad automática.
- Exportación CSV de participantes y bitácora.
- Búsqueda de participantes con *debounce*.
- Pantalla de carga y recuperación ante fallo de inicialización.

## 4. Arquitectura actual

```
index (HTML + CSS + JS inline)
├── CFG / constantes          configuración y listas blancas
├── Utilidades                esc, num, money, todayISO, must, $
├── Capa de datos             getSQL, IndexedDB, queryAll/One, runExec, esquema
├── Validación / auditoría    must(), audit_log
├── Renderers                 dashboard, salas, participantes, horarios,
│                             instructores, alquileres, paquetes, eventos
├── Modales                   formularios + askConfirm
├── Import / Export           SQLite, CSV, bitácora
└── Arranque                  initApp + wireEvents
```

Se mantuvo el formato **single-file** deliberadamente: es la forma en que la
herramienta se distribuye y se abre hoy (doble clic, sin servidor). Si se desea una
versión modular (`index.html` + `styles.css` + `js/*.js`), se puede hacer sin cambiar
la lógica, pero requeriría servir los módulos por HTTP(S) o usar scripts clásicos.

## 5. Notas de seguridad importantes

1. **`'unsafe-inline'` y `'unsafe-eval'` en la CSP**: son necesarios porque el HTML usa
   manejadores inline y porque WebAssembly (sql.js) compila con `WebAssembly.instantiate`.
   Sin `'unsafe-eval'` la app no arranca (detectado y corregido durante las pruebas).
   En un despliegue real se recomienda:
   - mover el JS a un archivo externo y usar **nonces/hashes** en la CSP;
   - publicar la CSP por **cabecera HTTP** (donde `frame-ancestors 'none'` sí aplica);
   - servir por **HTTPS** con `Strict-Transport-Security`.
2. **No hay autenticación**: es una herramienta local de un solo usuario. Los datos
   (incluyendo cédulas, teléfonos e ingresos) quedan en el IndexedDB del navegador en
   claro. Si se va a usar en varios puestos o a compartir el archivo `.sqlite`, hay que
   añadir control de acceso y cifrado del archivo de base de datos.
3. **El archivo `.sqlite` exportado contiene PII**: tratarlo como confidencial.
4. **CDN**: se fijó la versión y se verificó la integridad. Para entorno sin internet,
   se puede autocargar `sql-wasm.js/.wasm`, pero `file://` bloquea la carga local del
   `.wasm` en Chromium; en ese caso hay que servir la app por HTTP local.

## 6. Verificación realizada

- `node --check` sobre el script extraído: **sin errores de sintaxis**.
- Carga en Chromium real (file://), sin errores en consola.
- Render de KPIs, sedes, horarios, participantes y eventos: correcto.
- Prueba XSS con payload en nombre de participante: **no se ejecuta**, se muestra como texto; tampoco inyecta en atributos del modal.
- `PRAGMA foreign_keys = 1` y prueba de `ON DELETE CASCADE` entre sala/horario: correcto.
- Diálogo de confirmación: apertura, cancelación y no eliminación: correcto.
- Filtro global por sala sobre consultas parametrizadas: correcto.
- Sin desbordamiento horizontal: `scrollWidth === clientWidth`.

## 7. Recomendaciones futuras (no implementadas)

- Autenticación/roles y cifrado de la base de datos exportada.
- Backup programado descargable / sincronización con almacenamiento remoto.
- Tests automatizados (por ejemplo, con Playwright) sobre los flujos críticos.
- Migraciones versionadas (`user_version` de SQLite) en `ensureSchemaMigrations()`.
- Dividir en módulos y publicar CSP estricta por cabecera en un servidor local/HTTPS.
