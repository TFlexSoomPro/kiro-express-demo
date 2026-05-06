# Design Document: Flappy Kiro

## Overview

Flappy Kiro is a browser-based retro endless scroller game delivered as a single HTML file with embedded CSS and JavaScript. No build tools, bundlers, or server runtime are required — the player opens the file directly in a browser. The game renders to an HTML5 `<canvas>` element and uses the Web Audio API for sound.

The architecture follows a component-based game loop pattern with a central `GameEngine` coordinating six specialized components: `Renderer`, `PhysicsEngine`, `ObstacleManager`, `ScoreManager`, `AudioManager`, and `InputHandler`. A simple state machine (`Idle → Active → GameOver → Idle`) governs which components are active each frame.

### Key Design Decisions

- **Single-file delivery**: All CSS and JS are inlined in `index.html`. Asset files (`ghosty.png`, `jump.wav`, `game_over.wav`) remain as co-located files referenced by relative path, keeping the HTML file small while satisfying the "no server required" constraint.
- **Canvas-based rendering**: A 2D canvas gives full control over the retro sketchy aesthetic without CSS layout complexity.
- **Fixed logical resolution with CSS scaling**: The canvas is fixed at 480×640 px (play area) + 40 px HUD = 480×680 px total. CSS `object-fit`-style scaling via `transform: scale()` fits it to any viewport while preserving pixel-perfect aspect ratio.
- **Component isolation**: Each component owns its own state and exposes a minimal interface (`update(dt)`, `draw(ctx)`, `reset()`). This makes each component independently testable.
- **No external dependencies**: The entire game uses vanilla JS and the browser's built-in Canvas 2D and Web Audio APIs.

---

## Architecture

```mermaid
graph TD
    HTML[index.html] --> GE[GameEngine]
    GE --> SM[State Machine\nIdle / Active / GameOver]
    GE --> IH[InputHandler]
    GE --> AM[AudioManager]
    GE --> PE[PhysicsEngine]
    GE --> OM[ObstacleManager]
    GE --> SCM[ScoreManager]
    GE --> R[Renderer]

    IH -->|flap event| GE
    GE -->|update dt| PE
    GE -->|update dt| OM
    GE -->|update dt| SCM
    GE -->|draw ctx| R

    R -->|reads| PE
    R -->|reads| OM
    R -->|reads| SCM
```

### Game Loop

The game loop uses `requestAnimationFrame`. Each tick:

1. Compute `dt` (delta time in seconds, capped at 0.05 s to prevent spiral-of-death on tab blur).
2. Call `update(dt)` on active components based on current state.
3. Call `draw(ctx)` on the `Renderer`.

```mermaid
sequenceDiagram
    participant RAF as requestAnimationFrame
    participant GE as GameEngine
    participant PE as PhysicsEngine
    participant OM as ObstacleManager
    participant SCM as ScoreManager
    participant R as Renderer

    RAF->>GE: tick(timestamp)
    GE->>GE: dt = clamp(timestamp - lastTime, 0, 50ms)
    GE->>PE: update(dt)
    GE->>OM: update(dt)
    GE->>SCM: update(ghostX, pipes)
    GE->>R: draw(ctx)
    GE->>RAF: requestAnimationFrame(tick)
```

### State Machine

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Idle : all assets loaded
    Loading --> Error : asset load failure
    Idle --> Active : first flap input
    Active --> GameOver : collision detected
    GameOver --> Idle : flap input (restart)
```

---

## Components and Interfaces

### GameEngine

Central coordinator. Owns the canvas element, the game loop, and the state machine. Delegates all domain logic to sub-components.

```js
class GameEngine {
  constructor(canvas, assets)
  async init()                  // load assets, wire components, enter Idle
  start()                       // begin requestAnimationFrame loop
  tick(timestamp)               // main loop body
  handleFlap()                  // called by InputHandler on flap event
  transitionTo(state)           // 'idle' | 'active' | 'gameover'
  reset()                       // full state reset for restart
}
```

### PhysicsEngine

Owns the ghost's vertical position and velocity. Horizontal position is fixed at 120 px (¼ of canvas width).

```js
class PhysicsEngine {
  constructor(config)
  // config: { flapImpulse: -380, gravity: 1200, terminalVelocity: 600,
  //           ghostX: 120, initialY: 200, ghostSize: 40 }

  update(dt)                    // apply gravity, clamp velocity, integrate position
  flap()                        // set vy = flapImpulse (cancels current velocity)
  reset()                       // restore initial position and zero velocity
  getBoundingBox()              // returns { x, y, w: 40, h: 40 }
  isOutOfBounds(canvasHeight)   // true if ghost above top or below play area bottom
}
```

Physics equations per frame:
```
vy += gravity * dt
vy = clamp(vy, -Infinity, terminalVelocity)   // only clamp downward
y  += vy * dt
```

### ObstacleManager

Manages the list of active `Pipe` and `Cloud` objects. Handles spawning, scrolling, despawning, and collision detection.

```js
class ObstacleManager {
  constructor(config)
  // config: { scrollSpeed: 200, pipeInterval: 260, gapHeight: 160,
  //           minShaftHeight: 60, canvasWidth: 480, playAreaHeight: 640,
  //           cloudMinClearance: 40, cloudPipeExclusionZone: 80 }

  update(dt)                    // scroll all obstacles, spawn new ones, despawn off-screen
  reset()                       // clear all obstacles, reset spawn accumulator
  checkCollision(bbox)          // returns true if bbox overlaps any pipe or cloud
  getPipesPassedBy(ghostX)      // returns pipes whose center ghostX has just crossed
  draw(ctx)                     // delegates to each obstacle's draw method
}
```

**Pipe spawning logic**: A `spawnAccumulator` tracks horizontal distance scrolled. When it reaches `pipeInterval` (260 px), a new pipe pair is spawned at the right edge and the accumulator resets.

**Gap center randomization**: 
```
minGapCenter = minShaftHeight + gapHeight / 2        // = 60 + 80 = 140
maxGapCenter = playAreaHeight - minShaftHeight - gapHeight / 2  // = 640 - 60 - 80 = 500
gapCenter = random(minGapCenter, maxGapCenter)
```

**Cloud exclusion zone**: When spawning a cloud, candidate X positions within 80 px of any existing pipe's gap center X are rejected and re-sampled.

### ScoreManager

```js
class ScoreManager {
  constructor()
  update(ghostX, pipes)         // check if ghost has passed any new pipe center
  incrementScore()
  checkAndUpdateHighScore()     // called on game over
  reset()                       // score = 0, high score retained
  loadHighScore()               // reads localStorage
  saveHighScore()               // writes localStorage
  getScore()
  getHighScore()
}
```

localStorage key: `flappyKiroHighScore`

### AudioManager

Uses the Web Audio API with an `<audio>` element fallback. Gracefully degrades if neither is available.

```js
class AudioManager {
  constructor()
  async loadAll(assets)         // preload jump.wav and game_over.wav
  playFlap()
  playGameOver()
  resumeContext()               // called on first user interaction for autoplay policy
}
```

Audio playback strategy: Each sound is decoded into an `AudioBuffer`. On play, a new `AudioBufferSourceNode` is created and started — this allows overlapping flap sounds without needing to reset a single `<audio>` element.

### InputHandler

```js
class InputHandler {
  constructor(canvas, onFlap)
  attach()                      // add event listeners
  detach()                      // remove event listeners
}
```

Listens for:
- `keydown` on `window` where `event.code === 'Space'`
- `mousedown` on `canvas` where `event.button === 0`
- `touchstart` on `canvas` (single touch)

All three call `onFlap()`. The `GameEngine.handleFlap()` method is the single `onFlap` callback, which branches on current state.

### Renderer

Stateless drawing component. Reads state from other components each frame.

```js
class Renderer {
  constructor(ctx, assets, config)
  draw(state, physics, obstacles, score)
  drawBackground(ctx)           // light blue fill + sketch lines
  drawPipe(ctx, pipe)           // green shaft + cap
  drawCloud(ctx, cloud)         // rounded rectangle
  drawGhost(ctx, bbox, img)     // ghosty.png at 40×40
  drawHUD(ctx, score, highScore)
  drawGameOverOverlay(ctx, score)
  drawIdleOverlay(ctx)          // "Tap / Space to Start" hint
  drawErrorOverlay(ctx, message)
}
```

**Sketch line generation**: On initialization, a fixed set of random short line segments is pre-generated and stored. These are redrawn each frame over the background fill to create the retro texture without per-frame randomness (which would cause visual noise).

---

## Data Models

### Ghost State (owned by PhysicsEngine)

```js
{
  x: number,        // fixed at 120px
  y: number,        // current vertical position (top of sprite)
  vy: number,       // vertical velocity (px/s), positive = downward
}
```

### Pipe

```js
{
  type: 'pipe',
  x: number,        // left edge of pipe shaft
  gapCenter: number,// vertical center of the gap
  gapHeight: 160,   // constant
  width: 60,        // pipe shaft width
  capHeight: 20,    // height of the rectangular cap
  capOverhang: 8,   // how much wider the cap is on each side
  scored: boolean,  // true once ghost has passed this pipe's center
}
```

Derived geometry:
```
topPipeBottom    = gapCenter - gapHeight / 2
bottomPipeTop    = gapCenter + gapHeight / 2
topShaftRect     = { x, y: 0,              w: width, h: topPipeBottom - capHeight }
topCapRect       = { x: x - capOverhang,   y: topPipeBottom - capHeight, w: width + 2*capOverhang, h: capHeight }
bottomShaftRect  = { x, y: bottomPipeTop + capHeight, w: width, h: playAreaHeight - bottomPipeTop - capHeight }
bottomCapRect    = { x: x - capOverhang,   y: bottomPipeTop, w: width + 2*capOverhang, h: capHeight }
```

### Cloud

```js
{
  type: 'cloud',
  x: number,        // left edge
  y: number,        // top edge
  width: number,    // 80–140px
  height: number,   // 30–50px
  borderRadius: 12, // for rounded rectangle rendering
}
```

### GameConfig (constants)

```js
const CONFIG = {
  canvas: { width: 480, totalHeight: 680, playHeight: 640, hudHeight: 40 },
  ghost:  { x: 120, initialY: 200, size: 40 },
  physics:{ flapImpulse: -380, gravity: 1200, terminalVelocity: 600 },
  pipes:  { width: 60, gapHeight: 160, interval: 260, minShaftHeight: 60,
            capHeight: 20, capOverhang: 8 },
  clouds: { minWidth: 80, maxWidth: 140, minHeight: 30, maxHeight: 50,
            edgeClearance: 40, pipeExclusionZone: 80 },
  scroll: { speed: 200 },
  storage:{ highScoreKey: 'flappyKiroHighScore' },
};
```

### Asset Manifest

```js
const ASSETS = {
  ghost:    'assets/ghosty.png',
  jumpSfx:  'assets/jump.wav',
  gameOverSfx: 'assets/game_over.wav',
};
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Flap always sets velocity to the fixed impulse

*For any* vertical velocity the ghost currently has when a flap is triggered during the Active State, the resulting velocity SHALL equal the fixed flap impulse constant (cancelling prior velocity).

**Validates: Requirements 2.3**

---

### Property 2: Gravity accumulates velocity each frame

*For any* initial vertical velocity and any positive time delta, after one physics update the ghost's velocity SHALL equal the initial velocity plus `gravity × dt`.

**Validates: Requirements 2.4**

---

### Property 3: Terminal velocity clamping

*For any* vertical velocity value (including values far exceeding the terminal velocity), after a physics update the ghost's downward velocity SHALL never exceed 600 pixels per second.

**Validates: Requirements 2.5**

---

### Property 4: Pipe gap height invariant

*For any* generated pipe pair, the vertical distance between the bottom of the top pipe cap and the top of the bottom pipe cap SHALL always equal exactly 160 pixels.

**Validates: Requirements 3.4**

---

### Property 5: Pipe shaft minimum height invariant

*For any* generated pipe pair, both the top pipe shaft height and the bottom pipe shaft height SHALL each be at least 60 pixels.

**Validates: Requirements 3.3**

---

### Property 6: Obstacle scroll speed invariant

*For any* pipe or cloud at any horizontal position, after any positive time delta `dt` in the Active State, its x position SHALL decrease by exactly `200 × dt` pixels.

**Validates: Requirements 3.5, 4.4**

---

### Property 7: Off-screen obstacle despawn

*For any* pipe or cloud whose right edge has moved past x = 0 (fully off the left edge of the play area), it SHALL NOT appear in the active obstacle list.

**Validates: Requirements 3.6, 4.6**

---

### Property 8: Collision detection correctness

*For any* ghost bounding box and any pipe or cloud bounding box, the collision check SHALL return true if and only if the two axis-aligned rectangles overlap.

**Validates: Requirements 3.7, 4.5**

---

### Property 9: Cloud edge clearance invariant

*For any* spawned cloud, its top edge SHALL be at least 40 pixels from the top of the play area and its bottom edge SHALL be at least 40 pixels from the bottom of the play area.

**Validates: Requirements 4.1**

---

### Property 10: Cloud dimension bounds invariant

*For any* spawned cloud, its width SHALL be in the range [80, 140] pixels and its height SHALL be in the range [30, 50] pixels.

**Validates: Requirements 4.2**

---

### Property 11: Cloud-pipe exclusion zone invariant

*For any* spawned cloud and any existing pipe pair, the cloud's spawn x position SHALL NOT be within 80 pixels of that pipe pair's gap center x coordinate.

**Validates: Requirements 4.3**

---

### Property 12: Score increments exactly once per pipe

*For any* pipe pair, the score SHALL increment by exactly 1 the first time the ghost's horizontal center passes the pipe's horizontal center, and SHALL NOT increment again for the same pipe pair.

**Validates: Requirements 5.1**

---

### Property 13: HUD format invariant

*For any* non-negative integer score and high score, the HUD text SHALL match the format `Score: N | High: N` where N is the respective integer value.

**Validates: Requirements 5.2**

---

### Property 14: High score update invariant

*For any* current score and stored high score where the current score is strictly greater than the high score, after entering the Game Over state the stored high score SHALL equal the current score.

**Validates: Requirements 5.3**

---

### Property 15: High score persistence round-trip

*For any* non-negative integer high score value, saving it to localStorage and then loading it back SHALL return the same value.

**Validates: Requirements 5.4**

---

### Property 16: Score reset preserves high score

*For any* current score and high score, after a game reset the current score SHALL be 0 and the high score SHALL be unchanged.

**Validates: Requirements 5.5**

---

### Property 17: Game Over halts all movement

*For any* obstacle positions and ghost position at the moment of entering the Game Over state, after any positive time delta the positions SHALL remain unchanged.

**Validates: Requirements 6.3, 6.4**

---

### Property 18: Full restart resets all state

*For any* game state (arbitrary number of pipes and clouds, any ghost position, any score), after a restart trigger the active obstacle list SHALL be empty, the ghost SHALL be at its initial position with zero velocity, and the score SHALL be 0.

**Validates: Requirements 9.1**

---

### Property 19: Ghost sprite rendered at fixed size

*For any* ghost position, the ghost sprite SHALL always be drawn at exactly 40×40 pixels.

**Validates: Requirements 8.3**

---

## Error Handling

### Asset Load Failure

During initialization, all asset loads are wrapped in `Promise.allSettled`. If any asset fails:

1. The `GameEngine` transitions to an `Error` state.
2. The `Renderer` draws a red error overlay on the canvas with the message: `"Failed to load: <asset name>. Check that asset files are present."`.
3. The game loop does not start.
4. Audio failures are non-fatal: if audio assets fail, the `AudioManager` marks itself as disabled and the game continues silently (per Requirement 7.3).

### Audio Context Autoplay Policy

Modern browsers suspend the `AudioContext` until a user gesture. The `AudioManager` checks `context.state === 'suspended'` before every play call and calls `context.resume()` if needed. The `InputHandler` also calls `audioManager.resumeContext()` on the first flap event.

### Out-of-Bounds Ghost

If the ghost's y position moves above the top of the play area (y < 0) or below the bottom (y > 640), the `GameEngine` treats this as a collision and transitions to Game Over. This is checked in the main `tick()` after `PhysicsEngine.update()`.

### Delta Time Spike Protection

`dt` is capped at 50 ms (equivalent to ~20 FPS) to prevent the ghost from tunnelling through obstacles when the tab is backgrounded and then foregrounded.

### localStorage Unavailability

`ScoreManager.loadHighScore()` and `saveHighScore()` are wrapped in `try/catch`. If `localStorage` is unavailable (e.g., private browsing with storage blocked), the high score defaults to 0 and is not persisted. No error is shown to the player.

---

## Testing Strategy

### Overview

The game logic is implemented as pure, side-effect-free classes that can be instantiated and tested without a browser DOM. The `Renderer` and `AudioManager` are the only components with external dependencies (canvas context and Web Audio API), and both are designed to accept injected mocks.

### Unit Tests (Example-Based)

Focused on specific behaviors and edge cases:

- `PhysicsEngine`: flap sets correct velocity, gravity accumulates, out-of-bounds detection
- `ObstacleManager`: pipe spawning at correct intervals, despawn when off-screen, collision detection with known positions
- `ScoreManager`: score increment, high score update logic, localStorage round-trip
- `AudioManager`: graceful degradation when Web Audio API is unavailable
- `InputHandler`: correct events trigger flap callback
- `GameEngine`: state transitions (Idle→Active, Active→GameOver, GameOver→Idle)

### Property-Based Tests

Property-based testing is appropriate for this feature because the core game logic consists of pure functions (physics calculations, collision detection, obstacle generation, score management) with large input spaces where edge cases are hard to enumerate manually.

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript property-based testing library)

**Configuration**: Each property test runs a minimum of **100 iterations**.

**Tag format**: Each test is tagged with a comment:
`// Feature: flappy-kiro, Property N: <property text>`

Property tests to implement (one test per property):

| Property | Component | What varies |
|---|---|---|
| P1: Flap velocity reset | PhysicsEngine | Initial vy (any float) |
| P2: Gravity accumulation | PhysicsEngine | Initial vy, dt |
| P3: Terminal velocity clamp | PhysicsEngine | vy values above/below terminal |
| P4: Gap height invariant | ObstacleManager | Random gapCenter values |
| P5: Shaft minimum height | ObstacleManager | Random gapCenter values |
| P6: Scroll speed invariant | ObstacleManager | Obstacle x positions, dt values |
| P7: Despawn invariant | ObstacleManager | Obstacle x positions past left edge |
| P8: Collision detection | ObstacleManager | Ghost bbox, obstacle bbox positions |
| P9: Cloud edge clearance | ObstacleManager | Generated cloud y positions |
| P10: Cloud dimension bounds | ObstacleManager | Generated cloud dimensions |
| P11: Cloud-pipe exclusion | ObstacleManager | Cloud x, pipe gap center x |
| P12: Score once per pipe | ScoreManager | Ghost x crossing pipe center |
| P13: HUD format | Renderer | Score and high score integers |
| P14: High score update | ScoreManager | Score/high score pairs |
| P15: High score persistence | ScoreManager | High score integer values |
| P16: Score reset | ScoreManager | Score/high score pairs |
| P17: Game Over halts movement | GameEngine | Obstacle/ghost positions, dt |
| P18: Full restart reset | GameEngine | Arbitrary game states |
| P19: Ghost sprite size | Renderer | Ghost x/y positions |

### Integration Tests

- Full game initialization sequence (asset loading → Idle State)
- Restart sequence completes within one animation frame (≤16 ms)
- Canvas dimensions are 480×680 px

### Test File Structure

```
tests/
  unit/
    physics-engine.test.js
    obstacle-manager.test.js
    score-manager.test.js
    audio-manager.test.js
    input-handler.test.js
    game-engine.test.js
  property/
    physics-properties.test.js
    obstacle-properties.test.js
    score-properties.test.js
    renderer-properties.test.js
    game-engine-properties.test.js
  integration/
    initialization.test.js
    restart.test.js
```

### Running Tests

Tests use a standard Node.js test runner (Jest or Vitest) with jsdom for DOM simulation. The canvas context is mocked using a lightweight stub that records draw calls.

```bash
# Single run (no watch mode)
npx vitest --run
```
