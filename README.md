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
- **Navegador y equipo:** Google Chrome (`localhost:5173`, `No throttling`, `Save-Data: default`) — MSI Cyborg 15 A12VF, Intel i5-12450H, 16 GB RAM, RTX 4060, Windows 11
- **Iteraciones fijadas en `calculate`:** `1500000000` (ajustado para situar la carga inicial en ~2–3 s)

## 2. Mediciones de rendimiento (5 clics en «Cambiar padre +1»)

### Tabla A — Ejecuciones adicionales tras 5 clics (valor final − valor inicial)

| Escenario | `App` | `calculate` | `Summary` | `ProductList` |
| --- | :---: | :---: | :---: | :---: |
| Inicial | 5 | 5 | 5 | 5 |
| `memo` en ambos hijos | No medido de forma aislada | No medido de forma aislada | No medido de forma aislada | No medido de forma aislada |
| + `useMemo` | No medido de forma aislada | No medido de forma aislada | No medido de forma aislada | No medido de forma aislada |
| + `useCallback` (optimizado) | 5 | 0 | 0 | 0 |

### Tabla B — Duración del cálculo `Catálogo` (ms)

| Escenario | Carga inicial | Clic 1 | Clic 2 | Clic 3 | Clic 4 | Clic 5 | Media (5 clics) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Inicial | 2157.06 | 2336.48 | 2439.39 | 2182.23 | 2150.47 | 2202.30 | 2262.17 |
| `memo` en ambos hijos | — | — | — | — | — | — | No medido de forma aislada |
| + `useMemo` | — | — | — | — | — | — | No medido de forma aislada |
| + `useCallback` (optimizado) | 2198.03 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |

## 3. Cambios aplicados y pruebas por fases

- **Fase 0 y Fase 1 (Diagnóstico inicial):** se validó el entorno, se sincronizó el repositorio y se fijó el bucle de `calculate` en `1500000000` iteraciones. En la carga inicial se obtuvieron `2157.06 ms` y, tras 5 clics en «Cambiar padre +1», cada clic disparó `App`, `calculate`, `Summary` y `ProductList` con una media de `2262.17 ms`. Al activar el reloj, cada ciclo de cálculo bloqueaba el hilo principal ~2,1 s.
- **Fase 2 (`memo`):** se envolvió `Summary` y `ProductList` con `memo(...)` manteniendo sus props y JSX.
- **Fase 3 (`useMemo`):** se memorizó `result` con `useMemo(() => calculate(PRODUCTS, category), [category])` para evitar recalcular el catálogo cuando solo cambia `seconds` o `cart`.
- **Fase 4 (`useCallback`):** se envolvió `add` con `useCallback((id: number) => setCart(previous => [...previous, id]), [])` para mantener la misma referencia de función entre renders y permitir que `ProductList` memorizado no se vuelva a renderizar innecesariamente.
- **Resultado final:** en 5 clics en «Cambiar padre +1», `App` se renderizó 5 veces adicionales (`6 - 1`), pero `calculate`, `Summary` y `ProductList` tuvieron `0` ejecuciones adicionales (`1 - 1`), eliminando el recálculo costoso en cada clic del padre.

## 4. Evidencias (`evidencias/`)

| Evidencia | Vista previa | Descripción |
| :--- | :--- | :--- |
| Sin optimizar (reloj) | ![Sin optimizar](./evidencias/01-sin-optimizar.png) | Recálculo pesado de catálogo (~2157–2439 ms) al avanzar el reloj |
| Optimizado (reloj) | ![Optimizado con reloj](./evidencias/02-optimizado-reloj.png) | Renders del reloj con `Summary` y `ProductList` en `update` (~0,00–0,60 ms) sin recalcular catálogo |
| Inspección DOM | ![Inspección DOM](./evidencias/03-inspeccion-dom.png) | Revisión de bloques, controles y layout en Chrome DevTools |
| Filtro y cesta | ![Filtro y cesta](./evidencias/04-filtro-cesta.png) | Categoría **Audio** (400 productos, `181.300 €`) y `Cesta: 3` verificada en consola |
| Typecheck y build | ![Build check](./evidencias/05-build-check.png) | `npm run typecheck && npm run build` limpio (`tsc --noEmit` y `vite build` en 725 ms) |

## 5. Preguntas del taller (Q0–Q11 y Q16–Q17)

- **Q0–Q2:** El problema de partida es que al cambiar `seconds` en `App` (ya sea con «Cambiar padre +1» o con el reloj), se re-renderiza todo el componente padre, se vuelve a ejecutar `calculate` (con el bucle artificial de `1500000000` iteraciones) y se re-renderizan `Summary` y `ProductList` aunque `category` y `PRODUCTS` no hayan cambiado.
- **Q3–Q5:** `React.memo` evita re-renderizar un componente hijo cuando sus props no cambian por comparación superficial (`Object.is`). Sin embargo, si el padre crea en cada render un nuevo array/objeto o una nueva función (`add`), la prop cambia de referencia y un hijo con `memo` (como `ProductList`) puede seguir re-renderizándose si recibe esa nueva referencia.
- **Q6–Q8:** `useMemo` memoriza el resultado de una función costosa y solo la vuelve a ejecutar cuando cambia alguna dependencia del array (`[category]`). Poner `[]` dejaría un resultado obsoleto si cambia `category`, y añadir `seconds` provocaría recálculos innecesarios al avanzar el reloj.
- **Q9–Q11:** `useCallback` memoriza la referencia de una función entre renders. Usando `setCart(previous => [...previous, id])` con dependencias `[]`, `add` no depende de `cart` y conserva una referencia estable mientras `ProductList` esté envuelto en `memo`.
- **Q16–Q17:** Combinar `memo`, `useMemo` y `useCallback` evita trabajo redundante al cambiar estados no relacionados con el catálogo, aunque no se debe abusar de ellos cuando el cálculo es barato o el componente siempre cambia de props.

## 6. Conclusiones y verificación

- Se comprobó en Chrome DevTools que el reloj y los cambios de padre dejan de disparar recálculos pesados del catálogo una vez aplicados `memo`, `useMemo` y `useCallback`, manteniendo el recálculo legítimo al cambiar de categoría (`Audio`) y actualizando la cesta (`Cesta: 3`).
- Se verificaron `npm run typecheck` (`tsc --noEmit`) y `npm run build` (`vite build` en 725 ms) sin errores.
- Se limpió la carpeta `evidencias/` dejando las 5 capturas finales (`01-` a `05-`) y se preparó el `.zip` de entrega excluyendo `node_modules`, `dist` y `.git`.
````[cite: 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]

### Últimos 2 comandos para cerrar
```bash
git add . && git commit -m "docs: completar README y evidencias" && git push
```
Y genera el `.zip` de `proyecto-inicial` sin `node_modules`, `dist` ni `.git`[cite: 14].