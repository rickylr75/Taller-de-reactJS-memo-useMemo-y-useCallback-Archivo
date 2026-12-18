# Taller React · Catálogo

Requisitos: Node.js 22.12+ (o Node 20.19+), npm y navegador.

```bash
npm install
npm run dev
```

Abre la URL que aparece en terminal y `F12` → Consola. El reloj comienza pausado. Pulsa **Cambiar padre +1** o **Iniciar reloj**. Cambia la categoría para comprobar un recálculo legítimo. El tiempo mostrado es el del último cálculo, no el del render completo. Los logs cuentan ejecuciones; Profiler mide trabajo de render, no modificaciones DOM.

El proyecto inicial no usa las cuatro APIs estudiadas. Buscar/Cancelar tiene un fallo intencionado y Enfocar está pendiente. La carga artificial es únicamente didáctica. No se activa StrictMode ni React Compiler para aislar las mediciones; en aplicaciones reales conviene StrictMode. Recarga tras editar para comparar desde cero. Si la carga es demasiado baja, aumenta `3500000` a `15000000`.

Documentación: https://es.react.dev/reference/react/memo · https://es.react.dev/reference/react/useMemo · https://es.react.dev/reference/react/useCallback · https://es.react.dev/reference/react/useRef

## Estilos con Emotion

El proyecto utiliza TypeScript (TSX), `@emotion/react` y `@emotion/styled`. Los estilos están en `src/styles.ts`; los componentes estilizados se declaran fuera de `App` para conservar su identidad entre renders. No se necesita configuración especial de JSX porque se usa `styled` y el componente `Global`. Los ejercicios y las mediciones de la guía siguen siendo los mismos.

## Adaptación a TypeScript

La guía PDF sigue siendo válida: `App.jsx` pasa a `App.tsx` y `main.jsx` a `main.tsx`. Conserva los tipos al modificar las funciones. Para el reto de referencias, utiliza `useRef<HTMLInputElement>(null)` y `useRef<ReturnType<typeof setTimeout> | null>(null)`; comprueba que el identificador no sea `null` antes de cancelar. Ejecuta `npm run typecheck` para revisar tipos y `npm run build` para generar la compilación.

# Laboratorio React / Rendimiento (`React.memo`, `useMemo`, `useCallback`)

## 1. Datos generales y entorno

- **Autor / Grupo:** Ricardo Lerma — 2 DAW
- **Repositorio:** https://github.com/rickylr75/Taller-de-reactJS-memo-useMemo-y-useCallback-Archivo
- **Commit inicial:** `713f647`
- **Rama de trabajo:** `main`
- **Entorno:** Node `v22.19.0`, Git Bash, React 19, Vite `v6.3.5`, TypeScript, Emotion
- **Navegador y equipo:** Google Chrome (`localhost:5173`, `No throttling`, `Save-Data: default`, *Keep log* desactivado) — MSI Cyborg 15 A12VF, Intel i5-12450H, 16 GB RAM, RTX 4060, Windows 11
- **Iteraciones fijadas en `calculate`:** `1500000000` (ajustado para situar la carga inicial en ~2–5 s según carga del equipo)

## 2. Mediciones de rendimiento (5 clics en «Cambiar padre +1»)

### Tabla A — Ejecuciones adicionales tras 5 clics (valor final − valor inicial)

| Escenario | `App` | `calculate` | `Summary` | `ProductList` |
| --- | :---: | :---: | :---: | :---: |
| Inicial | 5 | 5 | 5 | 5 |
| `memo` en ambos hijos | 5 | 5 | 0 | 5 |
| + `useMemo` | 5 | 0 | 0 | 5 |
| + `useCallback` (optimizado) | 5 | 0 | 0 | 0 |

### Tabla B — Duración del cálculo `Catálogo` (ms)

| Escenario | Carga inicial | Clic 1 | Clic 2 | Clic 3 | Clic 4 | Clic 5 | Media (5 clics) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Inicial | 2157.06 | 2336.48 | 2439.39 | 2182.23 | 2150.47 | 2202.30 | 2262.17 |
| `memo` en ambos hijos | — | 10763.13 | 13529.16 | 21186.93 | 2181.14 | 10825.89 | 11697.25 |
| + `useMemo` | 5083.98 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| + `useCallback` (optimizado) | 2198.03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |

### Experimentos de referencia y aislamiento (1 clic en «Cambiar padre +1»)

| Experimento | Variación temporal en `App.tsx` | `App` | `calculate` | `Summary` | `ProductList` |
| --- | --- | :---: | :---: | :---: | :---: |
| Experimento A (`07`) | `items={[...result.items]}` (nueva referencia de array) | +1 (1 → 2) | 0 (1) | 0 (1) | +1 (1 → 2) |
| Experimento B (`08`) | `ProductList` sin `memo` (manteniendo `useMemo` y `useCallback`) | +1 (1 → 2) | 0 (1) | 0 (1) | +1 (1 → 2) |

## 3. Cambios aplicados y pruebas por fases

- **Fase 0 y Fase 1 (Diagnóstico inicial):** se validó el entorno, se sincronizó el repositorio y se fijó el bucle de `calculate` en `1500000000` iteraciones. En la carga inicial se obtuvieron `2157.06 ms` y, tras 5 clics en «Cambiar padre +1», cada clic disparó `App`, `calculate`, `Summary` y `ProductList` con una media de `2262.17 ms`.
- **Fase 2 (`memo` aislado):** con `memo` en `Summary` y `ProductList` (sin `useMemo` ni `useCallback`), 5 clics dispararon `App` (+5), `calculate` (+5, media `11697.25 ms`) y `ProductList` (+5), mientras `Summary` quedó en `0` renders adicionales.
- **Fase 3 (`+ useMemo` aislado):** al memorizar `calculate` con `[category]`, `calculate` bajó a `0` recálculos en 5 clics, pero `ProductList` siguió re-renderizándose (+5) porque `add` cambiaba de referencia en cada render del padre.
- **Fase 4 (`+ useCallback` optimizado):** al estabilizar `add` con `useCallback(..., [])` y restaurar `items={result.items}`, 5 clics dejaron `calculate`, `Summary` y `ProductList` en `0` ejecuciones adicionales.
- **Experimentos A y B:** tanto pasar `[...result.items]` (rompe igualdad referencial de `items`) como quitar `memo` de `ProductList` provocaron un re-render extra de `ProductList` en 1 clic del padre sin recalcular `calculate`.

## 4. Evidencias (`evidencias/`)

| Evidencia | Vista previa | Descripción |
| :--- | :--- | :--- |
| Sin optimizar (reloj) | ![Sin optimizar](./evidencias/01-sin-optimizar.png) | Recálculo pesado de catálogo (~2157–2439 ms) al avanzar el reloj |
| Optimizado (reloj) | ![Optimizado con reloj](./evidencias/02-optimizado-reloj.png) | Renders del reloj con `Summary` y `ProductList` en `update` (~0,00–0,60 ms) sin recalcular catálogo |
| Inspección DOM | ![Inspección DOM](./evidencias/03-inspeccion-dom.png) | Revisión de bloques, controles y layout en Chrome DevTools |
| Filtro y cesta | ![Filtro y cesta](./evidencias/04-filtro-cesta.png) | Categoría **Audio** (400 productos, `181.300 €`) y `Cesta: 3` verificada en consola |
| Typecheck y build | ![Build check](./evidencias/05-build-check.png) | `npm run typecheck && npm run build` limpio (`tsc --noEmit` y `vite build` en 725 ms) |
| `Object.is` e identidad | ![Object.is e identidad](./evidencias/06-object-is-identidad.png) | Comprobación de igualdad referencial y funciones en consola |
| Experimento A | ![Experimento A](./evidencias/07-exp-a-array-nuevo.png) | `items={[...result.items]}` fuerza re-render de `ProductList` en 1 clic sin recalcular |
| Experimento B | ![Experimento B](./evidencias/08-exp-b-sin-memo.png) | Quitar `memo` de `ProductList` fuerza re-render en 1 clic manteniendo `Summary` memorizado |
| Aislado `memo` | ![Aislado memo](./evidencias/09-aislado-memo.png) | 5 clics con solo `memo`: `App` 1→6, `calculate` 1→6, `ProductList` 1→6, `Summary` sin cambios |
| Aislado `+ useMemo` | ![Aislado useMemo](./evidencias/10-aislado-usememo.png) | 5 clics con `memo` + `useMemo`: `calculate` se queda en 1, `ProductList` sube a 6 por `add` |

## 5. Preguntas del taller (Q0–Q11 y Q16–Q17)

- **Q0–Q2:** El problema de partida es que al cambiar `seconds` en `App` (ya sea con «Cambiar padre +1» o con el reloj), se re-renderiza todo el componente padre, se vuelve a ejecutar `calculate` (con el bucle artificial de `1500000000` iteraciones) y se re-renderizan `Summary` y `ProductList` aunque `category` y `PRODUCTS` no hayan cambiado.
- **Q3–Q5:** `React.memo` evita re-renderizar un componente hijo cuando sus props no cambian por comparación superficial (`Object.is`). Sin embargo, si el padre crea en cada render un nuevo array/objeto (`[...result.items]`) o una nueva función (`add`), la prop cambia de referencia y `ProductList` vuelve a renderizarse.
- **Q6–Q8:** `useMemo` memoriza el resultado de una función costosa y solo la vuelve a ejecutar cuando cambia alguna dependencia del array (`[category]`). Poner `[]` dejaría un resultado obsoleto si cambia `category`, y añadir `seconds` provocaría recálculos innecesarios al avanzar el reloj.
- **Q9–Q11:** `useCallback` memoriza la referencia de una función entre renders. Usando `setCart(previous => [...previous, id])` con dependencias `[]`, `add` no depende de `cart` y conserva una referencia estable mientras `ProductList` esté envuelto en `memo`.
- **Q16–Q17:** Combinar `memo`, `useMemo` y `useCallback` evita trabajo redundante al cambiar estados no relacionados con el catálogo, aunque no se debe abusar de ellos cuando el cálculo es barato o el componente siempre cambia de props.

## 6. Conclusiones y verificación

- Se comprobó en Chrome DevTools el efecto aislado de cada capa (`memo`, `+ useMemo`, `+ useCallback`) y de las rupturas referenciales (`[...result.items]` y quitar `memo` en `ProductList`).
- Se verificaron `npm run typecheck` (`tsc --noEmit`) y `npm run build` (`vite build` en 725 ms) sin errores.
- Se conservaron las evidencias `01-` a `10-` en `evidencias/` y se dejó `src/App.tsx` restaurado con la optimización completa.
````[cite: 3, 4, 5, 6]

Comprueba en tu carpeta `evidencias/` que los nombres de archivo coincidan exactamente con `06-object-is-identidad.png`, `07-exp-a-array-nuevo.png`, `08-exp-b-sin-memo.png`, `09-aislado-memo.png` y `10-aislado-usememo.png` antes del `commit` y `push`[cite: 3, 4, 5, 6].