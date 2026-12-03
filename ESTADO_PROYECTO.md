# Estado del proyecto — OmniAgenda

> **Remoto (2026-11-16):** `git@github.com:DvloprBn/omniagenda.git` (rama `main`, 16 commits, público como los demás de `dvlopmnt/`). Antes de la primera subida se escaneó toda la historia (sin secretos) y se reescribió para sustituir un dato personal en una prueba (`escape-html.util.test.ts`); los hashes anteriores ya no existen. Copia de seguridad del estado previo: solo en el scratchpad de esa sesión.

> Bitácora día a día. Se actualiza cada vez que se pide o al cerrar un hito. La estrategia y las
> decisiones que no cambian seguido viven en [`PLAN_DESARROLLO.md`](./PLAN_DESARROLLO.md).
>
> **Nota de origen (2026-09-10):** este proyecto arranca leyendo `projects/espiral/`,
> `projects/delyDoggy/`, `dvlopmnt/login/` y `dvlopmnt/gallery/`, que conservan intacta su propia
> documentación como referencia. Se reutilizan sus **patrones probados**, nunca sus decisiones de
> negocio. Este archivo arranca **vacío a propósito**: es la bitácora de este proyecto y de
> ningún otro.
>
> **Antes de repetir un error ya conocido:** [`../../DocumentacionProyecto/Bridge/`](../../DocumentacionProyecto/Bridge/).

Última actualización: **2026-09-11** (Vista de Día construida + corregido un bug real de zona horaria en `?date=`)

---

## 1. Dónde estamos

**Fases 0 a 4 completas y verificadas + Fase 5a + vínculo recurso↔cuenta + Fase 5b en
construcción.** Backend completo (motor, identidad, permisos por calendario, API de agenda,
colchón entre sucursales, vínculo opcional recurso↔cuenta) y un **frontend real** — login de 2
pantallas, sesión por cookies, panel protegido con selector de sucursal, y ahora la **primera
vista de calendario real con arrastrar y soltar** (Semana). El dueño ya confirmó visualmente la
Fase 5a el 2026-09-11 ("se ve bien, aún no tiene nada" — exactamente lo esperado de unos
cimientos); la Vista de Semana que se acaba de construir es la primera pieza que le pone
contenido real. **Sin herramienta de navegador en esta sesión** — lo verificable por HTTP/build se
verificó de verdad; el dueño ya probó el arrastre en su propio navegador y confirmó: "se siente
muy natural, funciona muy bien, mueve entre columnas sin retrasos".

Estructura real en disco:

| Carpeta / archivo | Estado |
|---|---|
| `docker-compose.yml` | ✅ 4 servicios (db 5439 · redis 6384 · backend 3060 · frontend 3061). Contexto de build del backend = raíz del repo (para incluir `omniagenda_core`) |
| `.env.example` / `.env` | ✅ `.env` local con contraseñas de prueba (gitignored) |
| `omniagenda_core/` | ✅ **v0.2.0** — CommonJS; `ResourceBooking`/`ConflictCandidate` con `calendarId` y `crossCalendarBufferMinutes` (colchón entre calendarios, conflicto DURO). **63 pruebas** `node:test` + `tsx` |
| `omniagenda_backend/` | ✅ 14 modelos, 5 migraciones; `auth`/`two-factor`/`roles`/`users`/`security-events`/`mail`/`calendar-access` (fail-closed) + `resources`/`calendars`/`schedule-rules`/`time-off`/`bookings` (escritor único)/`availability`/`me` (vínculo recurso↔cuenta, `GET /me/schedule`). **51 pruebas Jest** + `auth-sweep.sh` (27) + `agenda-e2e.sh` (23) + `checks/` de Fase 2 |
| `omniagenda_frontend/` | ✅ Fase 5a + 🔶 **Fase 5b en construcción** — Next.js 16.3.1 + React 19.2.4 + Tailwind 4 + CSS propio. `lib/server-fetch.ts` + `lib/client-api.ts` (cliente de API real) · `proxy.ts` (protección de `/agenda/*`) · `/login` (2 pantallas) · `/agenda?view=&date=&cal=` (protegido: `ViewSwitcher`+`DateNav` nuevos, estado en la URL) — **Semana y Día reales** (`time-grid-view.tsx`, componente único con `daysCount: 1\|7`: rejilla de **24 horas completas**, arrastrar-y-soltar con Pointer Events propios + alternativa de teclado real, `PATCH` optimista con reversión ante `409`/`403`, confirmado en navegador real por el dueño), Agenda (formaliza la lista de 5a), Mes/Línea de tiempo pendientes (aviso honesto en la UI, no simuladas) · `lib/calendar-nav.ts` (+ `parseDateInZone`/`addMonthsInZone`, conscientes de zona) + `lib/grid-math.ts` (aritmética pura, **20 pruebas `node:test`+`tsx`**) · `/estado` · `/` |

> El detalle por fases y sus verificaciones está íntegro en `docs/historial/ESTADO_HASTA_2026-12-03.md` (movido el 2026-12-03).

**Lo que NO existe todavía (a propósito, por fase):** Mes/Línea de tiempo de la Fase 5b · cron /
correo real / `.ics` (Fase 6) · Stripe (Fase 7) · servicios de documentación en el compose
(Fase 8) · negocio de demostración concreto para la Fase 9. `RESEND_API_KEY` es un placeholder —
el flujo de correo es real pero no entrega.

---

## 2. Contexto real levantado el 2026-09-10

Antes de escribir una sola línea de esta documentación se leyó código y documentación real:

- **Bridge completo** (README, 11 lecciones de arquitectura, checklist de seguridad de 9+2+3
  rondas de auditoría).
- **Espiral**: `appointments.service.ts` (2,276 líneas), `appointments.cron.ts`,
  `appointment-status.constants.ts`, los modelos `artists` / `artist_locations` /
  `artist_time_off` / `appointments` / `budget_requests` / `recurring_expenses` del schema, y
  `week-calendar.tsx` (713 líneas).
- **Dely Doggy**: `agenda.service.ts`, los modelos `events` / `event_items` /
  `employee_assignments` / `local_deliveries` / `delivery_routes`, y `lib/mexico-calendar.ts`.
- **OmniUser** (`dvlopmnt/login`): estado real de la base de auth — jerarquía de roles con
  `level`/`max_count`, 2FA TOTP, 25 pruebas `jest`, `PRUEBAS_SEGURIDAD.md` con 9 pruebas OWASP.
- **gallery**: política real de animación (CSS puro; `motion` probado y retirado).
- **Asclepios**: solo para confirmar que planeaba copiar el modelo de Espiral — y quedó
  **explícitamente fuera** de las decisiones de este proyecto.
- **Puertos** de los 6 proyectos que corren en este host, para no chocar.

---

## 3. Hallazgo que definió la estrategia

**Tres proyectos ya escribieron su propia agenda por separado, y un cuarto planeaba copiar la
primera a mano.** Es la misma divergencia que ya obligó a sacar el Bridge a una ruta externa,
ocurriendo esta vez en el código en lugar de en la documentación. Detalle completo en
`PLAN_DESARROLLO.md` §0.1.

---

## 4. Próximo paso

**Fase 5b — Mes, luego Línea de tiempo.** Semana y Día (ambas con arrastrar y soltar real,
comparten `TimeGridView`) ya están construidas y verificadas (ver arriba y
`DOCUMENTO_VIVO_ARQUITECTURA.md` §14/§15); Agenda formaliza la lista que ya existía en 5a. Faltan
Mes (cuadrícula de solo lectura, sin arrastre de precisión horaria) y Línea de tiempo (la más
distinta: carriles por recurso, no por hora). Cada una se construye y se verifica antes de pasar
a la siguiente, mismo ritmo que el resto del proyecto.

**Cómo correr lo que ya existe:**
```
cd /home/bn/DvloprBn/dvlopmnt/Planner
# Núcleo (no necesita Docker — TypeScript puro, CommonJS):
cd omniagenda_core && npm install && npm test && npm run typecheck && npm run build
# Stack + base de datos (el backend construye el núcleo dentro de su propia imagen):
cd .. && cp .env.example .env          # solo la 1ª vez; rellena las contraseñas + secretos
docker compose up -d --build           # migra + siembra; frontend :3061 · api :3060
# En el navegador: http://localhost:3061  ->  "Entrar al panel"  ->  login con una cuenta sembrada
# Pruebas y comprobaciones (con el stack arriba):
docker compose exec -T omniagenda_backend npm test              # 51 pruebas Jest
docker compose exec -T omniagenda_backend npm run build         # typecheck completo backend
docker compose exec -T omniagenda_frontend npm test             # 20 pruebas node:test (calendario/rejilla)
docker compose exec -T omniagenda_frontend sh -lc "NODE_ENV=production npx next build"  # build frontend
bash omniagenda_backend/test/auth-sweep.sh                       # 27 casos de control de acceso
bash omniagenda_backend/test/agenda-e2e.sh                       # 23 casos de la API de agenda
docker compose exec -T omniagenda_db psql -U omniagenda_user -d omniagenda_db \
  -v ON_ERROR_STOP=1 -f - < omniagenda_backend/prisma/checks/double_booking.sql
node omniagenda_backend/prisma/checks/status-sync.mjs
docker compose down                    # detener (los datos de Postgres persisten)
```

Cuentas de prueba sembradas: `<rol>+omniagenda@example.com` (rol ∈ super/director/admin/manager/
staff/usuario), contraseña `TestOnly123!`. `staff` es `manager` de **ambas** sucursales; `usuario`
es `booker` de Centro. Cuenta extra `estilista+omniagenda@example.com` (rol `usuario`, misma
contraseña) — vinculada al recurso estilista del seed (`resources.user_id`): al entrar ve su
propia agenda combinada de las 2 sucursales en `GET /me/schedule`.

---

## 5. Preguntas abiertas que bloquean algo

**Bloqueo de la Fase 5b — CERRADO el 2026-09-11.** El dueño abrió `http://localhost:3061` y
confirmó: "se ve bien". Con una precisión clave, esperada y correcta: "aún creo que no tiene
nada, funcional pero da información del sistema y permite entrar a la zona admin" — exactamente
lo que la Fase 5a **debía** ser (cimientos: sesión real, panel protegido, selector de sucursal),
no todavía el producto real. Esa falta de contenido es el trabajo que le toca a la Fase 5b, no un
defecto de la 5a. **Fase 5b queda desbloqueada.**

La pregunta que bloqueaba antes de esta (cuál es el negocio de demostración, pregunta abierta #2
de `PLAN_DESARROLLO.md` §11) quedó **cerrada** el 2026-09-11: estética multisucursal. Las otras
cuatro de esa lista se pueden seguir respondiendo mientras tanto.

---

## Historial de cambios

| Fecha | Cambio |
|---|---|
| 2026-10-31 | **Enlace al checklist de seguridad corregido en `CLAUDE.md`.** Apuntaba a `Bridge/CHECKLIST_SEGURIDAD_PRELANZAMIENTO.md` (congelado el 2026-10-03, sin 3 vulnerabilidades registradas después); ahora apunta a `Biblioteca/10_Ingenieria/seguridad/INDICE.md`. Solo el enlace; nada más cambió. Sin comitear en el repo del proyecto (hay más cambios locales sin comitear): se comitea al correr `/barrido-docs` (su paso 4b revisa también otras reglas en conflicto). |
| 2026-09-11 | **Fase 5b, 2º incremento: Vista de Día + corrección de un bug real de zona horaria.** `week-view.tsx` se generalizó a `time-grid-view.tsx` (`TimeGridView`, `daysCount: 1\|7`) al construir Día y notar que no había nada específico de "semana" en la lógica de arrastre. **Bug encontrado y corregido**: `?date=2026-09-11` se parseaba con `new Date(...)` directo — JavaScript lo interpreta como medianoche UTC, que en Ciudad de México (UTC-6) es las 18:00 del día ANTERIOR; la Vista de Día mostraba el 10 de septiembre en vez del 11, sin reservas (la Vista de Semana no lo expuso al construirse por pura coincidencia de la fecha de prueba usada). Corregido con `parseDateInZone`/`addMonthsInZone` nuevas en `calendar-nav.ts` — el mismo patrón de bug vivía también en `date-nav.tsx` (botón "Hoy", del lado del cliente, mezclando parseo UTC con mutación en la zona del NAVEGADOR del visitante). **Verificado con reinicio limpio TOTAL**: `GET /agenda?view=day&date=2026-09-11` → 3 bloques reales y etiqueta "vie 11" correcta; **20/20 pruebas del frontend** (+4 que reproducen el bug exacto); sin regresión en núcleo (63/63), Jest backend (51/51), `auth-sweep.sh` (27/27), `agenda-e2e.sh` (23/23). Documentado en `DOCUMENTO_VIVO_ARQUITECTURA.md` §15. |
| 2026-09-11 | **Arrastrar-y-soltar de la Vista de Semana confirmado por el dueño en su navegador.** Primera vez en el proyecto que se confirma cómo se SIENTE una superficie interactiva real (antes solo login/formularios): "se siente muy natural, funciona muy bien, mueve entre columnas sin retrasos". Cierra la última pieza sin verificar del primer incremento de la Fase 5b (ver DOCUMENTO_VIVO_ARQUITECTURA.md §14). Sin cambios de código — solo constancia de la confirmación. |
| 2026-09-11 | **Vista de Semana corregida tras la primera revisión real del dueño: 24h completas + 17 reservas de demostración.** Retroalimentación positiva ("me agrada, incluso lo veo mejor formateado que el de Espiral") con dos hallazgos concretos: (1) la rejilla solo mostraba 07:00–21:00 — corregido a las 24 horas completas (`GRID_START_HOUR=0`/`GRID_END_HOUR=24` en `grid-math.ts`; las etiquetas de hora se generan sin el `+1` que habría duplicado la medianoche); (2) la única reserva sembrada vivía 3 meses en el futuro (2026-12-15, fecha fija de los scripts de prueba), así que abrir el panel en "hoy" mostraba una semana vacía — el dueño pidió explícitamente datos de prueba suficientes para revisar cada funcionalidad, **sin necesidad de borrarlos después: se quedan en el seed hasta producción**. Se agregó un 5º bloque a `seed.ts` (`DEMO_BOOKINGS`, 17 reservas con fechas FIJAS del 2026-09-07 al 2026-09-19 — nunca relativas a "hoy" en tiempo de ejecución, para que la siembra siga siendo idempotente y predecible): las 2 sucursales, los 3 recursos, y los 4 estados reales de una reserva. **Verificado con reinicio limpio TOTAL**: seed idempotente (18 `bookings` estables en 2 corridas seguidas), `GET /agenda?view=week&date=2026-09-09` real por curl → 9 bloques en Centro / 2 en Norte, exactamente 24 etiquetas de hora en el margen; sin regresión en núcleo (63/63), Jest backend (51/51), `auth-sweep.sh` (27/27), `agenda-e2e.sh` (23/23), ni las 16 pruebas del frontend. Documentado en `DOCUMENTO_VIVO_ARQUITECTURA.md` §14. |


Filas anteriores: `docs/historial/ESTADO_HASTA_2026-12-03.md`.
