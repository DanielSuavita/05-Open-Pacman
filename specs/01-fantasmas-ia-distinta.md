# Spec 01: fantasmas-ia-distinta

**Date:** 2026-12-31

**State:** Implemented

**Objective:** Implementar cuatro fantasmas con comportamientos de IA distintos para Pac-Man

## Scope

**Incluye (in):**
- Agregar 2 fantasmas más al laberinto (pasar de 2 a 4), iniciando todos en la jaula/pen (fila 14).
- Definir 4 comportamientos de IA inspirados en la clase clásica de Pac-Man:
  - **Blinky** (`kind: 'blinky'`): agresivo, persigue la celda actual de Pac-Man usando distancia Manhattan.
  - **Pinky** (`kind: 'pinky'`): emboscada, apunta a 4 celdas delante de la posición actual de Pac-Man en su dirección de movimiento.
  - **Inky** (`kind: 'inky'`): impredecible, usa una combinación errática de la posición de Pac-Man y un desplazamiento para definir su objetivo.
  - **Clyde** (`kind: 'clyde'`): tímido, persigue a Pac-Man cuando está lejos (>3 celdas), pero se dirige a su esquina cuando la distancia es ≤3 celdas.
- Actualizar `GHOST_COLORS` en `render.js` para asignar el color correcto a cada fantasma del orden: rojo, rosa, cian, naranja.
- Modificar `decideGhost()` en `game.js` para manejar los 4 nuevos `kind` values.

**No incluye (NOT in):**
- Cambiar las reglas del juego (puntuación, vidas, estado de victoria/derrota).
- Modificar el diseño del laberinto (`MAZE_STR`).
- Agregar new modo de juego, power-ups o multiplayer.
- Cambiar la velocidad de Pac-Man o los fantasmas.
- Persistencia entre sesiones.

## Data model

### `GHOST_STARTS` (en `maze.js`)

Array de 4 objetos, todos en la jaula (y = 14):

| Índice | `x` | `y` | `kind` | Comportamiento |
|--------|-----|-----|--------|----------------|
| 0 | 13 | 14 | `'blinky'` | Agresivo — persigue a Pac-Man |
| 1 | 14 | 14 | `'pinky'` | Emboscada — 4 celdas delante |
| 2 | 12 | 14 | `'inky'` | Impredecible — objetivo errático |
| 3 | 15 | 14 | `'clyde'` | Tímido — huye si está cerca |

### `GHOST_COLORS` (en `render.js`)

```js
const GHOST_COLORS = [ '#ff0000', '#ffb8ff', '#00ffff', '#ffb852' ];
//                     blinky   pinky   inky    clyde
```

### `decideGhost` — nuevos casos en `game.js`

- **`blinky`**: Igual que el `'hunter'` actual. Elige la dirección que minimiza `|nx - px| + |ny - py|`, donde `(px, py)` es la redondeada de la posición actual de Pac-Man.
- **`pinky`**: Calcula la meta = posición de Pac-Man + 4 celdas en su `dir` actual. Si la celda de meta es un muro, busca la celda transitable válida más cercana en esa dirección.
- **`inky`**: Define su objetivo combinando la posición de Pac-Man con un desplazamiento aleatorio (o la posición relativa de otro fantasma), generando rutas que no apuntan directamente a Pac-Man.
- **`clyde`**: Si la distancia Manhattan a Pac-Man es > 3, se comporta como Blinky (persigue). Si la distancia es ≤ 3, se dirige a su "esquina" (una celda fija en el laberinto, por ejemplo la celda opuesta de la jaula) para alejarse.

## Implementation plan

1. **Actualizar `GHOST_STARTS` en `src/js/maze.js`** — agregar 2 entradas más para un total de 4 fantasmas, manteniendo `y: 14` y distribuyendo `x` en 12, 13, 14, 15 dentro de la jaula. Agregar `kind: 'blinky'`, `'pinky'`, `'inky'`, `'clyde'` respectivamente.
2. **Extender `decideGhost` en `src/js/game.js`** — agregar los cuatro casos `if/else if` (o `switch`) para `blinky`, `pinky`, `inky`, `clyde` con la lógica descrita en el apartado de Data model. Mantener la lógica existente para los `kind` que ya puedan estar presentes.
3. **Reordenar `GHOST_COLORS` en `src/js/render.js`** — asegurar que el orden coincida con `GHOST_STARTS`: `[ '#ff0000', '#ffb8ff', '#00ffff', '#ffb852' ]` (blinky, pinky, inky, clyde).
4. **Probar la partida** — abrir `src/index.html` en un navegador, iniciar una nueva partida y verificar:
   - Se muestran 4 fantasmas con sus colores correspondientes.
   - Blinky persigue directamente a Pac-Man.
   - Pinky intenta interceptar 4 celdas delante.
   - Inky se mueve de forma errática.
   - Clyde persigue desde lejos y se aleja cuando Pac-Man se acerca a ≤3 celdas.
   - Todos empiezan dentro de la jaula.
5. **Verificar que no se rompan funcionalidades existentes** — jugar una partida completa para confirmar que los fantasmas no causan colisiones inesperadas ni errores en el HUD o el estado del juego.

## Acceptance criteria

- [x] Al iniciar una nueva partida aparecen exactamente 4 fantasmas.
- [x] Blinky (`kind: 'blinky'`) persigue la posición actual de Pac-Man usando distancia Manhattan.
- [x] Pinky (`kind: 'pinky'`) apunta 4 celdas delante de Pac-Man en su dirección de movimiento.
- [x] Inky (`kind: 'inky'`) se mueve de forma impredecible, no siempre directo a Pac-Man.
- [x] Clyde (`kind: 'clyde'`) persigue cuando está >3 celdas de distancia; huye a su esquina cuando está ≤3 celdas.
- [x] Los colores son: rojo (Blinky), rosa (Pinky), cian (Inky), naranja (Clyde).
- [x] Todos los fantasmas empiezan en la jaula (fila 14, x: 12/13/14/15).
- [x] No hay errores en la consola y el juego funciona hasta el estado 'won' o 'lost'.

## Decisions taken and discarded

| Decision | Justification |
|----------|---------------|
| Nombres clásicos (Blinky/Pinky/Inky/Clyde) | El usuario solicitó específicamente "nombres clásicos" y están profundamente asociados con el comportamiento de cada fantasma en la cultura de Pac-Man. |
| 4 celdas para emboscada de Pinky | El usuario indicó "4 celdas"; suficiente para anticipar el movimiento sin ser abrumador. |
| 3 celdas para que Clyde huya | El usuario indicó "3 celdas"; umbral claro para cambiar de persigue a retirada. |
| Todos inician en la jaula (fila 14) | El usuario solicitó "en la jaula donde comienzan todos los fantasmas"; mantiene la tradición de empezar todos juntos. |
| Usar los 4 colores ya definidos en `render.js` | Los colores `#ff0000`, `#00ffff`, `#ffb8ff`, `#ffb852` ya existían; reordenarlos evita agregar new constantes. |
| Mantener `GHOST_SPEED` y `PACMAN_SPEED` sin cambios | Las velocidades actuales funcionan bien con la mecánica de alineación a la cuadrícula; no es necesario modificarlas para nuevos comportamientos. |

## Identified risks

- **Comportamiento de Inky muy aleatorio**: Si el desplazamiento aleatorio es demasiado grande, Inky puede parecer caótico en lugar de "impredecible". Se recomienda probar y ajustar el rango del desplazamiento.
- **Umbral de Clyde (3 celdas)**: Dependiendo del diseño del laberinto, Clyde podría huir demasiado pronto o demasiado tarde. Es importante jugar-testear para encontrar el equilibrio.
- **Orden de colores vs. orden de fantasmas**: Si alguien vuelve a ordenar `GHOST_STARTS` sin actualizar `GHOST_COLORS`, los colores no coincidirán. Se documenta la relación en el spec para evitar confusiones.
- **Compatibilidad con futura expansión**: Agregar nuevos `kind` values en `decideGhost` requiere mantener el `if/else if` (o `switch`) actualizado. Documentar esto en el spec ayuda a futuras extensiones.
