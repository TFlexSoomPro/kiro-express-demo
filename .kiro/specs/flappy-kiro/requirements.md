# Requirements Document

## Introduction

Flappy Kiro is a browser-based retro endless scroller game inspired by Flappy Bird. The player controls a ghost character (Kiro mascot) through an infinite scrolling obstacle course of green pipes and floating cloud platforms. The game runs entirely in the browser using HTML, CSS, and JavaScript with no server required. It features a sketchy/retro hand-drawn visual style in light blue tones, audio feedback for player actions, and a persistent high score display.

## Glossary

- **Game**: The Flappy Kiro browser application as a whole.
- **Player**: The human operating the game via keyboard or mouse/touch input.
- **Ghost**: The player-controlled sprite rendered using `assets/ghosty.png`.
- **Pipe**: A green obstacle extending inward from the top or bottom edge of the play area, rendered as a shaft with a cap, always appearing in top-bottom pairs with a gap between them.
- **Gap**: The vertical opening between a top pipe and its paired bottom pipe through which the Ghost must pass.
- **Cloud**: A floating rounded-rectangle obstacle that appears within the play area and must be avoided.
- **Play Area**: The main scrolling game canvas, excluding the HUD bar.
- **HUD**: The dark status bar fixed at the bottom of the screen displaying Score and High Score.
- **Score**: The count of Pipe pairs the Ghost has successfully passed through in the current session.
- **High Score**: The highest Score achieved across all sessions, persisted in browser local storage.
- **Flap**: A single upward impulse applied to the Ghost in response to player input.
- **Gravity**: The constant downward acceleration applied to the Ghost during gameplay.
- **Game Over**: The state entered when the Ghost collides with a Pipe, Cloud, or the Play Area boundary.
- **Idle State**: The state before the first input of a session where the Ghost hovers and obstacles do not scroll.
- **Active State**: The state during which obstacles scroll and the Score increments.
- **Renderer**: The component responsible for drawing all visual elements to the canvas each frame.
- **Physics Engine**: The component responsible for applying Gravity and Flap impulses to the Ghost.
- **Obstacle Manager**: The component responsible for spawning, scrolling, and despawning Pipes and Clouds.
- **Score Manager**: The component responsible for tracking Score and High Score.
- **Audio Manager**: The component responsible for loading and playing sound assets.
- **Input Handler**: The component responsible for capturing keyboard, mouse, and touch events.

---

## Requirements

### Requirement 1: Game Initialization

**User Story:** As a Player, I want the game to load and display a ready state in my browser, so that I can start playing immediately without any installation or server setup.

#### Acceptance Criteria

1. THE Game SHALL run entirely in a web browser using a single HTML file with embedded or co-located CSS and JavaScript, requiring no server-side runtime.
2. THE Game SHALL load all assets (`assets/ghosty.png`, `assets/jump.wav`, `assets/game_over.wav`) before entering the Idle State.
3. IF any asset fails to load, THEN THE Game SHALL display a visible error message in the Play Area and halt initialization.
4. WHEN the Game finishes loading, THE Renderer SHALL display the Play Area with the retro sketchy background, the Ghost centered horizontally and positioned in the upper-middle vertical region, and the HUD at the bottom.
5. WHEN the Game finishes loading, THE Ghost SHALL perform a gentle vertical hover animation in the Idle State to indicate readiness.

---

### Requirement 2: Player Input and Ghost Flap Mechanics

**User Story:** As a Player, I want to control the Ghost by pressing a key or clicking/tapping, so that I can navigate through obstacles.

#### Acceptance Criteria

1. THE Input Handler SHALL accept the following inputs as a Flap trigger: spacebar keypress, left mouse button click on the Play Area, and a single finger tap on the Play Area on touch-enabled devices.
2. WHEN a Flap trigger is received during the Idle State, THE Game SHALL transition to the Active State and apply a single upward Flap impulse to the Ghost.
3. WHEN a Flap trigger is received during the Active State, THE Physics Engine SHALL apply a single upward Flap impulse to the Ghost, cancelling any current vertical velocity.
4. WHILE the Active State is active, THE Physics Engine SHALL apply a constant downward Gravity acceleration to the Ghost each frame.
5. THE Physics Engine SHALL clamp the Ghost's downward velocity to a maximum terminal velocity of 600 pixels per second to prevent uncontrollable falling.
6. WHEN a Flap trigger is received during the Game Over state, THE Game SHALL restart and transition to the Idle State.

---

### Requirement 3: Pipe Obstacles

**User Story:** As a Player, I want green pipes to scroll toward me from the right, so that I have a consistent and recognizable obstacle to navigate.

#### Acceptance Criteria

1. WHILE the Active State is active, THE Obstacle Manager SHALL spawn Pipe pairs at a fixed horizontal interval of 260 pixels measured from the right edge of the Play Area.
2. THE Obstacle Manager SHALL render each Pipe pair as a top Pipe extending downward from the top edge and a bottom Pipe extending upward from the bottom edge of the Play Area, each with a visible rectangular cap at its inner end.
3. THE Obstacle Manager SHALL randomize the vertical center of the Gap for each new Pipe pair within a range that keeps both the top and bottom Pipe shafts at least 60 pixels tall.
4. THE Obstacle Manager SHALL maintain a fixed Gap height of 160 pixels for all Pipe pairs.
5. WHILE the Active State is active, THE Obstacle Manager SHALL scroll all Pipes leftward at a constant speed of 200 pixels per second.
6. WHEN a Pipe pair has fully exited the left edge of the Play Area, THE Obstacle Manager SHALL remove it from the active obstacle list.
7. WHEN the Ghost's bounding box overlaps with any Pipe shaft or Pipe cap, THE Game SHALL transition to the Game Over state.

---

### Requirement 4: Cloud Obstacles

**User Story:** As a Player, I want floating cloud-shaped obstacles in the play area, so that the game has additional variety beyond pipes.

#### Acceptance Criteria

1. WHILE the Active State is active, THE Obstacle Manager SHALL spawn Cloud obstacles at randomized vertical positions within the Play Area, at a minimum vertical clearance of 40 pixels from the top and bottom edges.
2. THE Renderer SHALL draw each Cloud as a filled rounded rectangle with a width between 80 and 140 pixels and a height between 30 and 50 pixels, using a light grey or white fill with a sketchy-style border.
3. THE Obstacle Manager SHALL ensure that no Cloud spawns within 80 pixels horizontally of an existing Pipe Gap center to avoid creating unnavigable sections.
4. WHILE the Active State is active, THE Obstacle Manager SHALL scroll all Clouds leftward at the same speed as Pipes (200 pixels per second).
5. WHEN the Ghost's bounding box overlaps with any Cloud, THE Game SHALL transition to the Game Over state.
6. WHEN a Cloud has fully exited the left edge of the Play Area, THE Obstacle Manager SHALL remove it from the active obstacle list.

---

### Requirement 5: Scoring

**User Story:** As a Player, I want to see my current score and all-time high score, so that I can track my progress and compete with myself.

#### Acceptance Criteria

1. WHEN the Ghost's horizontal center passes the horizontal center of a Pipe pair for the first time, THE Score Manager SHALL increment the Score by 1.
2. THE Renderer SHALL display the current Score and High Score in the HUD bar in the format `Score: N | High: N` where N is the respective integer value.
3. WHEN the Game Over state is entered and the current Score exceeds the stored High Score, THE Score Manager SHALL update the High Score to the current Score.
4. THE Score Manager SHALL persist the High Score to browser `localStorage` under the key `flappyKiroHighScore` so that it survives page reloads.
5. WHEN the Game transitions to the Idle State at the start of a new session, THE Score Manager SHALL reset the current Score to 0 while retaining the High Score.

---

### Requirement 6: Game Over State

**User Story:** As a Player, I want clear feedback when I lose, so that I know the game has ended and can restart quickly.

#### Acceptance Criteria

1. WHEN the Game Over state is entered, THE Audio Manager SHALL play `assets/game_over.wav` once.
2. WHEN the Game Over state is entered, THE Renderer SHALL overlay a semi-transparent panel on the Play Area displaying the text "Game Over", the final Score, and a "Press Space / Tap to Restart" prompt.
3. WHEN the Game Over state is entered, THE Obstacle Manager SHALL halt all obstacle scrolling and spawning.
4. WHEN the Game Over state is entered, THE Physics Engine SHALL halt all Ghost movement.
5. WHEN the Game Over state is entered, THE Ghost SHALL remain visible at its final position.

---

### Requirement 7: Audio Feedback

**User Story:** As a Player, I want audio cues for my actions, so that the game feels responsive and engaging.

#### Acceptance Criteria

1. WHEN a Flap trigger is received during the Active State, THE Audio Manager SHALL play `assets/jump.wav` once per Flap.
2. THE Audio Manager SHALL load all audio assets during game initialization before the Idle State is entered.
3. IF the browser does not support the Web Audio API or the `<audio>` element, THEN THE Game SHALL continue to function without audio and SHALL NOT display an error to the Player.
4. WHERE the Player's browser has autoplay restrictions, THE Audio Manager SHALL resume the audio context on the first user interaction.

---

### Requirement 8: Visual Style

**User Story:** As a Player, I want a retro sketchy hand-drawn visual style, so that the game has a distinctive and charming aesthetic.

#### Acceptance Criteria

1. THE Renderer SHALL draw the Play Area background as a solid light blue fill (`#d0e8f0` or visually equivalent) with overlaid hand-drawn-style sketch lines or texture to create a retro aesthetic.
2. THE Renderer SHALL draw all Pipes in a solid green color (`#4caf50` or visually equivalent) with a slightly darker green border to suggest a hand-drawn outline.
3. THE Renderer SHALL render the Ghost sprite using `assets/ghosty.png` scaled to a consistent size of 40×40 pixels.
4. THE Renderer SHALL draw the HUD bar as a dark filled rectangle spanning the full width of the canvas at the bottom, with Score text rendered in a light or white color using a pixel-art or monospace font.
5. THE Renderer SHALL maintain a fixed canvas resolution of 480×640 pixels (width × height, excluding the HUD bar height of 40 pixels), scaling the canvas element via CSS to fit the browser viewport while preserving the aspect ratio.

---

### Requirement 9: Restart and Session Management

**User Story:** As a Player, I want to restart the game quickly after a Game Over, so that I can keep playing without reloading the page.

#### Acceptance Criteria

1. WHEN a Flap trigger is received during the Game Over state, THE Game SHALL clear all active Pipes and Clouds, reset the Ghost to its initial position and velocity, reset the Score to 0, and transition to the Idle State.
2. THE Game SHALL complete the full restart sequence described in criterion 1 within one animation frame (≤16 ms) so that the transition feels instantaneous.
3. WHEN the Game transitions to the Idle State after a restart, THE Renderer SHALL display the Play Area in its initial appearance with no residual obstacles visible.
