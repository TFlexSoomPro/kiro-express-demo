# Implementation Plan: Flappy Kiro

## Overview

Implement Flappy Kiro as a single `index.html` file with all CSS and JavaScript inlined. The game uses an HTML5 canvas, the Web Audio API, and a component-based game loop. Implementation proceeds bottom-up: pure logic components first (PhysicsEngine, ObstacleManager, ScoreManager), then AudioManager and InputHandler, then the Renderer, and finally the GameEngine that wires everything together.

Tests live in `tests/unit/`, `tests/property/`, and `tests/integration/` as plain `.js` files loaded by a `tests/index.html` browser test runner page. No build tools, bundlers, or npm are required — all test libraries are loaded from CDN.

## Tasks

- [ ] 1. Project scaffolding and browser test infrastructure
  - Create `index.html` with a `<canvas id="gameCanvas">` element, a `<script>` block, and a `<style>` block
  - Create `src/` directory to hold component class files (each component in its own `.js` file) so they can be loaded by both `index.html` and the test runner
  - Create `tests/index.html` — the browser test runner page that:
    - Loads Mocha from CDN: `https://unpkg.com/mocha/mocha.js` and `https://unpkg.com/mocha/mocha.css`
    - Loads Chai from CDN: `https://unpkg.com/chai/chai.js`
    - Loads fast-check from CDN: `https://unpkg.com/fast-check/dist/fast-check.min.js`
    - Loads all component source files from `../src/` via `<script>` tags
    - Loads all test files from `tests/unit/`, `tests/property/`, and `tests/integration/` via `<script>` tags
    - Calls `mocha.run()` after all scripts are loaded
    - Includes a `<div id="mocha">` element for Mocha's HTML reporter output
  - Create the `tests/unit/`, `tests/property/`, and `tests/integration/` directories with placeholder `.gitkeep` files
  - _Requirements: 1.1_

- [ ] 2. Implement PhysicsEngine
  - [ ] 2.1 Implement the `PhysicsEngine` class in `src/physics-engine.js`
    - Constructor accepts `config` (`flapImpulse`, `gravity`, `terminalVelocity`, `ghostX`, `initialY`, `ghostSize`)
    - `update(dt)`: apply `vy += gravity * dt`, clamp `vy` to `terminalVelocity`, integrate `y += vy * dt`
    - `flap()`: set `vy = flapImpulse` (cancels prior velocity)
    - `reset()`: restore `y = initialY`, `vy = 0`
    - `getBoundingBox()`: return `{ x, y, w: 40, h: 40 }`
    - `isOutOfBounds(canvasHeight)`: return true if `y < 0` or `y + ghostSize > canvasHeight`
    - _Requirements: 2.3, 2.4, 2.5_

  - [ ]* 2.2 Write unit tests for PhysicsEngine
    - Create `tests/unit/physics-engine.test.js` using Mocha `describe`/`it` blocks and Chai `assert`
    - Test that `flap()` sets `vy` to `flapImpulse` regardless of prior velocity
    - Test that `update(dt)` accumulates gravity correctly for a known `dt`
    - Test that `update(dt)` clamps `vy` at `terminalVelocity`
    - Test `reset()` restores initial state
    - Test `isOutOfBounds()` for ghost above top and below bottom
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 2.3, 2.4, 2.5_

  - [ ]* 2.3 Write property tests for PhysicsEngine
    - Create `tests/property/physics-properties.test.js` using Mocha + fast-check (`fc.assert`, `fc.property`)
    - **Property 1: Flap always sets velocity to the fixed impulse**
    - **Validates: Requirements 2.3**
    - **Property 2: Gravity accumulates velocity each frame**
    - **Validates: Requirements 2.4**
    - **Property 3: Terminal velocity clamping**
    - **Validates: Requirements 2.5**
    - Tag each test: `// Feature: flappy-kiro, Property N: <property text>`
    - Add the script tag for this file to `tests/index.html`

- [ ] 3. Implement ObstacleManager
  - [ ] 3.1 Implement the `ObstacleManager` class in `src/obstacle-manager.js` — pipe logic
    - Constructor accepts `config` (`scrollSpeed`, `pipeInterval`, `gapHeight`, `minShaftHeight`, `canvasWidth`, `playAreaHeight`, `cloudMinClearance`, `cloudPipeExclusionZone`)
    - Internal `spawnAccumulator` tracks horizontal distance scrolled; spawn a new pipe pair when it reaches `pipeInterval`
    - Pipe gap center randomized: `minGapCenter = minShaftHeight + gapHeight/2`, `maxGapCenter = playAreaHeight - minShaftHeight - gapHeight/2`
    - `update(dt)`: scroll all obstacles left by `scrollSpeed * dt`, increment accumulator, spawn/despawn as needed
    - `reset()`: clear all obstacles, reset accumulator
    - `getPipesPassedBy(ghostX)`: return pipes whose center `ghostX` has just crossed and whose `scored` flag is false; mark them `scored = true`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

  - [ ] 3.2 Implement cloud spawning and collision detection in `ObstacleManager`
    - Cloud spawn: randomize `y` within edge clearance bounds, randomize `width` [80–140] and `height` [30–50], reject x positions within 80 px of any existing pipe gap center x
    - `checkCollision(bbox)`: AABB overlap test against all active pipes (shaft + cap rects) and clouds
    - _Requirements: 3.7, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [ ]* 3.3 Write unit tests for ObstacleManager
    - Create `tests/unit/obstacle-manager.test.js` using Mocha + Chai
    - Test pipe spawning fires at correct accumulator threshold
    - Test pipes despawn when right edge passes x = 0
    - Test `checkCollision` returns true for overlapping boxes and false for non-overlapping
    - Test `getPipesPassedBy` marks pipe as scored and does not double-count
    - Test cloud y position respects edge clearance
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 3.1, 3.3, 3.4, 3.6, 3.7, 4.1, 4.5_

  - [ ]* 3.4 Write property tests for ObstacleManager
    - Create `tests/property/obstacle-properties.test.js` using Mocha + fast-check
    - **Property 4: Pipe gap height invariant**
    - **Validates: Requirements 3.4**
    - **Property 5: Pipe shaft minimum height invariant**
    - **Validates: Requirements 3.3**
    - **Property 6: Obstacle scroll speed invariant**
    - **Validates: Requirements 3.5, 4.4**
    - **Property 7: Off-screen obstacle despawn**
    - **Validates: Requirements 3.6, 4.6**
    - **Property 8: Collision detection correctness**
    - **Validates: Requirements 3.7, 4.5**
    - **Property 9: Cloud edge clearance invariant**
    - **Validates: Requirements 4.1**
    - **Property 10: Cloud dimension bounds invariant**
    - **Validates: Requirements 4.2**
    - **Property 11: Cloud-pipe exclusion zone invariant**
    - **Validates: Requirements 4.3**
    - Tag each test: `// Feature: flappy-kiro, Property N: <property text>`
    - Add the script tag for this file to `tests/index.html`

- [ ] 4. Checkpoint — open `tests/index.html` in a browser and confirm all tests pass
  - Open `tests/index.html` directly in a browser (no server needed) and confirm all Mocha tests pass. Ask the user if any questions arise.

- [ ] 5. Implement ScoreManager
  - [ ] 5.1 Implement the `ScoreManager` class in `src/score-manager.js`
    - `update(ghostX, pipes)`: call `getPipesPassedBy(ghostX)` on the obstacle list and call `incrementScore()` for each returned pipe
    - `incrementScore()`: `score += 1`
    - `checkAndUpdateHighScore()`: if `score > highScore`, set `highScore = score` and call `saveHighScore()`
    - `reset()`: `score = 0`; high score is retained
    - `loadHighScore()`: read `localStorage.getItem('flappyKiroHighScore')`, parse as integer, default to 0; wrapped in try/catch
    - `saveHighScore()`: write `localStorage.setItem('flappyKiroHighScore', highScore)`; wrapped in try/catch
    - `getScore()` / `getHighScore()`: simple getters
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [ ]* 5.2 Write unit tests for ScoreManager
    - Create `tests/unit/score-manager.test.js` using Mocha + Chai
    - Test `incrementScore()` increases score by 1
    - Test `checkAndUpdateHighScore()` updates when score > highScore and does not update when score ≤ highScore
    - Test `reset()` zeroes score but preserves high score
    - Test `loadHighScore()` / `saveHighScore()` round-trip using a stub that replaces `localStorage` on the global object
    - Test graceful degradation when localStorage throws
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 5.1, 5.3, 5.4, 5.5_

  - [ ]* 5.3 Write property tests for ScoreManager
    - Create `tests/property/score-properties.test.js` using Mocha + fast-check
    - **Property 12: Score increments exactly once per pipe**
    - **Validates: Requirements 5.1**
    - **Property 13: HUD format invariant** _(tested via ScoreManager getters feeding Renderer format string)_
    - **Validates: Requirements 5.2**
    - **Property 14: High score update invariant**
    - **Validates: Requirements 5.3**
    - **Property 15: High score persistence round-trip**
    - **Validates: Requirements 5.4**
    - **Property 16: Score reset preserves high score**
    - **Validates: Requirements 5.5**
    - Tag each test: `// Feature: flappy-kiro, Property N: <property text>`
    - Add the script tag for this file to `tests/index.html`

- [ ] 6. Implement AudioManager
  - [ ] 6.1 Implement the `AudioManager` class in `src/audio-manager.js`
    - `loadAll(assets)`: decode `jump.wav` and `game_over.wav` into `AudioBuffer` objects via Web Audio API; mark `disabled = true` on any failure (non-fatal)
    - `playFlap()`: create and start a new `AudioBufferSourceNode` for the jump buffer (allows overlapping sounds)
    - `playGameOver()`: create and start a new `AudioBufferSourceNode` for the game-over buffer
    - `resumeContext()`: call `context.resume()` if `context.state === 'suspended'`
    - Gracefully degrade if `AudioContext` is unavailable (set `disabled = true`, no error thrown)
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

  - [ ]* 6.2 Write unit tests for AudioManager
    - Create `tests/unit/audio-manager.test.js` using Mocha + Chai
    - Test that `playFlap()` and `playGameOver()` do not throw when `disabled = true`
    - Test that `resumeContext()` calls `context.resume()` when state is `'suspended'` (use a plain object stub for the AudioContext)
    - Test graceful degradation when `AudioContext` constructor throws
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 7.3, 7.4_

- [ ] 7. Implement InputHandler
  - [ ] 7.1 Implement the `InputHandler` class in `src/input-handler.js`
    - `constructor(canvas, onFlap)`: store references
    - `attach()`: add `keydown` listener on `window` (filter `event.code === 'Space'`), `mousedown` on canvas (filter `event.button === 0`), `touchstart` on canvas
    - `detach()`: remove all listeners added by `attach()`
    - All three event types call `onFlap()`
    - _Requirements: 2.1_

  - [ ]* 7.2 Write unit tests for InputHandler
    - Create `tests/unit/input-handler.test.js` using Mocha + Chai
    - Test that spacebar keydown triggers `onFlap`
    - Test that left mouse button click on canvas triggers `onFlap`
    - Test that touchstart on canvas triggers `onFlap`
    - Test that `detach()` stops events from firing
    - Use a minimal canvas stub (`{ addEventListener, removeEventListener }`) rather than a real DOM element
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 2.1_

- [ ] 8. Implement Renderer
  - [ ] 8.1 Implement the `Renderer` class in `src/renderer.js` — background and HUD
    - `constructor(ctx, assets, config)`: pre-generate fixed sketch line segments for the background texture (store as array, reuse each frame)
    - `drawBackground(ctx)`: fill `#d0e8f0`, then draw pre-generated sketch lines
    - `drawHUD(ctx, score, highScore)`: dark filled rect at bottom 40 px, white monospace text `Score: N | High: N`
    - _Requirements: 5.2, 8.1, 8.4, 8.5_

  - [ ] 8.2 Implement the `Renderer` class — obstacles and ghost
    - `drawPipe(ctx, pipe)`: green shaft (`#4caf50`) + darker border, rectangular cap with overhang
    - `drawCloud(ctx, cloud)`: filled rounded rectangle, light grey/white fill with sketchy border
    - `drawGhost(ctx, bbox, img)`: `ctx.drawImage(img, bbox.x, bbox.y, 40, 40)`
    - _Requirements: 3.2, 4.2, 8.2, 8.3_

  - [ ] 8.3 Implement the `Renderer` class — overlays
    - `drawIdleOverlay(ctx)`: "Tap / Space to Start" hint text centered in play area
    - `drawGameOverOverlay(ctx, score)`: semi-transparent panel, "Game Over" heading, final score, "Press Space / Tap to Restart" prompt
    - `drawErrorOverlay(ctx, message)`: red overlay with error message text
    - `draw(state, physics, obstacles, score)`: top-level draw dispatcher that calls the appropriate sub-methods based on `state`
    - _Requirements: 1.3, 1.4, 6.2_

  - [ ]* 8.4 Write unit tests for Renderer
    - Create `tests/unit/renderer.test.js` using Mocha + Chai
    - Use a plain object stub for the canvas 2D context (record calls to `fillText`, `fillRect`, etc.)
    - Test `drawHUD` writes the correct format string to the context stub
    - Test `drawGameOverOverlay` is called when state is `'gameover'`
    - Test `drawIdleOverlay` is called when state is `'idle'`
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 5.2, 6.2_

  - [ ]* 8.5 Write property tests for Renderer
    - Create `tests/property/renderer-properties.test.js` using Mocha + fast-check
    - **Property 13: HUD format invariant** _(verify format string `Score: N | High: N` for arbitrary non-negative integers)_
    - **Validates: Requirements 5.2**
    - **Property 19: Ghost sprite rendered at fixed size**
    - **Validates: Requirements 8.3**
    - Tag each test: `// Feature: flappy-kiro, Property N: <property text>`
    - Add the script tag for this file to `tests/index.html`

- [ ] 9. Checkpoint — open `tests/index.html` in a browser and confirm all tests pass
  - Open `tests/index.html` directly in a browser (no server needed) and confirm all Mocha tests pass. Ask the user if any questions arise.

- [ ] 10. Implement GameEngine and state machine
  - [ ] 10.1 Implement the `GameEngine` class in `src/game-engine.js` — initialization and state machine
    - `constructor(canvas, assets)`: instantiate all six components with CONFIG values
    - `async init()`: load assets via `Promise.allSettled`; on any image/audio failure transition to `Error` state; call `inputHandler.attach()`; enter `Idle` state
    - `transitionTo(state)`: update internal state, call `reset()` on relevant components when entering `Idle`
    - `handleFlap()`: branch on current state — `idle` → transition to `Active` + `physics.flap()` + `audio.resumeContext()`; `active` → `physics.flap()` + `audio.playFlap()`; `gameover` → `reset()` + transition to `Idle`
    - _Requirements: 1.2, 1.3, 2.2, 2.6, 9.1, 9.2_

  - [ ] 10.2 Implement the `GameEngine` class — game loop
    - `start()`: call `requestAnimationFrame(this.tick)`
    - `tick(timestamp)`: compute `dt = clamp((timestamp - lastTime) / 1000, 0, 0.05)`; if state is `active`, call `physics.update(dt)`, `obstacles.update(dt)`, `score.update(ghostX, pipes)`; check `physics.isOutOfBounds(640)` and `obstacles.checkCollision(bbox)` — if either true, transition to `GameOver` + `audio.playGameOver()` + `score.checkAndUpdateHighScore()`; call `renderer.draw(state, physics, obstacles, score)`; schedule next frame
    - _Requirements: 2.4, 3.5, 4.4, 6.1, 6.3, 6.4_

  - [ ] 10.3 Implement the idle hover animation
    - In `Idle` state, apply a gentle sinusoidal offset to the ghost's rendered y position (do not modify PhysicsEngine state)
    - _Requirements: 1.5_

  - [ ]* 10.4 Write unit tests for GameEngine
    - Create `tests/unit/game-engine.test.js` using Mocha + Chai
    - Use stubs for all six sub-components (plain objects with no-op methods)
    - Test `Idle → Active` transition on first flap
    - Test `Active → GameOver` transition on collision
    - Test `GameOver → Idle` transition on flap
    - Test that `reset()` clears obstacles, resets ghost position, and zeroes score
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 2.2, 2.6, 6.3, 6.4, 9.1_

  - [ ]* 10.5 Write property tests for GameEngine
    - Create `tests/property/game-engine-properties.test.js` using Mocha + fast-check
    - **Property 17: Game Over halts all movement**
    - **Validates: Requirements 6.3, 6.4**
    - **Property 18: Full restart resets all state**
    - **Validates: Requirements 9.1**
    - Tag each test: `// Feature: flappy-kiro, Property N: <property text>`
    - Add the script tag for this file to `tests/index.html`

- [ ] 11. Wire everything into index.html
  - [ ] 11.1 Inline all component classes into `index.html`
    - Embed `CONFIG`, `ASSETS`, `PhysicsEngine`, `ObstacleManager`, `ScoreManager`, `AudioManager`, `InputHandler`, `Renderer`, and `GameEngine` inside a single `<script>` block (copy from `src/` files)
    - Add CSS in a `<style>` block: dark background body, centered canvas, `transform: scale()` viewport fitting that preserves 480×680 aspect ratio
    - On `DOMContentLoaded`, instantiate `GameEngine`, call `engine.init()`, then `engine.start()`
    - _Requirements: 1.1, 8.5_

  - [ ] 11.2 Verify canvas dimensions and CSS scaling
    - Set `canvas.width = 480`, `canvas.height = 680` in JS
    - CSS scales the canvas element to fit the viewport using `transform: scale(min(vw/480, vh/680))`
    - _Requirements: 8.5_

- [ ] 12. Integration tests
  - [ ]* 12.1 Write integration test: full initialization sequence
    - Create `tests/integration/initialization.test.js` using Mocha + Chai
    - Mock asset loading, instantiate `GameEngine`, call `init()`, assert state is `'idle'` and canvas dimensions are 480×680
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 1.2, 1.4, 8.5_

  - [ ]* 12.2 Write integration test: restart sequence timing
    - Create `tests/integration/restart.test.js` using Mocha + Chai
    - Simulate a game-over state, trigger a flap, measure time for `reset()` to complete, assert ≤ 16 ms
    - Add the script tag for this file to `tests/index.html`
    - _Requirements: 9.2_

- [ ] 13. Final checkpoint — open `tests/index.html` in a browser and confirm all tests pass
  - Open `tests/index.html` directly in a browser (no server needed) and confirm all Mocha tests pass. Ask the user if any questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at natural breaks
- Property tests validate universal correctness properties (Properties 1–19 from the design document)
- Unit tests validate specific examples and edge cases
- All tests run in the browser via `tests/index.html` — no Node.js, npm, or build tools required
- Test libraries (Mocha, Chai, fast-check) are loaded from CDN; no local installation needed
- Component source files live in `src/` so they can be shared between `index.html` and the test runner without duplication
