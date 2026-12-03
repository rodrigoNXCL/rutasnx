# Cambio 2026-12-03 — Filtro de fechas en informes

## Estado

- **Desplegado** en producción (Cloudflare Workers).
- **Version ID**: `61094e14-2ef0-4d9a-9da3-52af6182dde8`
- **Commit**: `36a44b9` (`fix: filtrar informes por fecha de ruta sin desfase UTC`)
- **Base de datos**: sin cambios ni migraciones.

## Problema reportado

Al generar informes por rango de fechas, el resultado incluía rutas del día siguiente al límite superior. Ejemplo: un informe del **01/11/2026 al 30/11/2026** mostraba rutas del **01/12/2026**.

## Causa raíz

Los endpoints ya consultaban la columna `viajes.fecha`, pero antes de ejecutar la consulta convertían el rango a UTC:

```ts
const utcHasta = new Date(Date.UTC(hAno, hMes - 1, hDia + 1, 3, 0, 0))
  .toISOString()
  .split('T')[0]
```

Para `hasta = 2026-11-30`, el cálculo generaba `2026-12-01`. El filtro `.lte('fecha', '2026-12-01')` incluía las rutas del 01/12.

## Solución

Se eliminó la conversión UTC y el desplazamiento de un día. Ahora el rango se compara directamente contra `viajes.fecha` (columna `DATE`) de forma inclusiva:

```ts
.gte('fecha', desde)
.lte('fecha', hasta)
```

## Endpoints corregidos

- `GET /api/admin/informes`
- `GET /api/admin/informes/puntos`
- `GET /api/admin/resumen-diario`
- `GET /api/admin/viajes` (usado por `/admin/rutas`)
- `GET /api/cliente/informes`
- `GET /api/cliente/informes/puntos`
- `GET /api/cliente/resumen-diario`

Con esto quedan alineados los informes del admin, subadmin y cliente, además de los reportes que consumen estos endpoints.

## Validación

- `npx tsc --noEmit`: OK
- `npm test`: 21 pruebas OK
- `npm run build`: OK
- ESLint sobre los archivos modificados: sin errores

## Notas operativas

- No se requieren migraciones SQL ni cambios de configuración.
- Al ser PWA, después del deploy puede ser necesario un hard refresh para cargar el nuevo shell/JS.
