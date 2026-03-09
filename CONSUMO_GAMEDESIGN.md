# ConSumo-Style Endless Arcade (Top-Down) — 512x512 @ 60 FPS

This is an implementation-ready **event/pseudocode spec** you can build in **GDevelop, Construct, or plain JS**.
It is optimized for mobile (drag analog movement, low object counts, pooled spawns).

---

## 1) Core Setup

- **Canvas / Layout:** `512 x 512`
- **Frame rate:** `60 FPS`
- **Arena center:** `(256, 256)`
- **Dohyo radius:** `200`
- **Player start:** `(256, 256)`

### Layers / UI
- `Game` layer: arena + player + items
- `UI` layer: score (top-left), weight gauge (top-center), hearts (top-right), game over overlay

---

## 2) Variables

### Global / Scene variables
```text
scoreLbs = 0
lives = 3
level = 1
weightGauge = 0            // 0..100
challengeUnlocked = false  // true when scoreLbs >= 1010
spawnTimer = random(0.5, 0.8)
gameOver = false
```

### Player variables
```text
playerRadius = 18
playerMaxRadius = 100
playerSpeed = 140          // px/s
playerVX = 0
playerVY = 0
edgeElasticity = 0.6
enemyElasticity = 0.6
```

### Spawn tuning by level
Use linear ramps with clamping:
```text
goodWeight(level):  L1-3 -> 60%, L8+ -> 40%
badWeight(level):   L1-3 -> 20%, L8+ -> 35%
pufferWeight(level):L1-3 -> 5%,  L8+ -> 15%
enemyWeight(level): always 15%

// Practical interpolation for levels 1..8
progress = clamp((level - 1) / 7, 0, 1)
GoodPct   = lerp(60, 40, progress)
BadPct    = lerp(20, 35, progress)
PufferPct = lerp(5, 15, progress)
EnemyPct  = 15

// Spawn interval faster after level 5
spawnMin = (level <= 5) ? 0.5 : max(0.30, 0.5 - 0.03*(level-5))
spawnMax = (level <= 5) ? 0.8 : max(0.50, 0.8 - 0.03*(level-5))
```

### Item values
```text
GOOD items:
  Apple +8 lbs/gauge
  Fish +20 lbs/gauge
  Rice +50 lbs/gauge

BAD items:
  Core -8 gauge
  Skeleton -20 gauge
  Moldy -50 gauge

Pufferfish:
  -1 life

Enemy sumo:
  bounce only, no direct damage
```

---

## 3) Objects

- `ArenaCircle` (visual tan circle)
- `ArenaBorderRedSquare` (visual red square border)
- `PlayerSumoPurple` (circle collider radius = `playerRadius`)
- `ItemGoodApple`, `ItemGoodFish`, `ItemGoodRice`
- `ItemBadCore`, `ItemBadSkeleton`, `ItemBadMoldy`
- `ItemPuffer`
- `EnemySumoRed`
- `UI_WeightBarBG`, `UI_WeightBarFillRed` (200px wide)
- `UI_Heart1/2/3`
- `UI_ScoreText`
- `UI_GameOverPanel`

All moving items should carry instance vars:
```text
vx, vy, itemRadius, itemType
```

---

## 4) Initialization Event (Scene Start)

```pseudo
On scene start:
  scoreLbs = 0
  lives = 3
  level = 1
  weightGauge = 0
  challengeUnlocked = false
  gameOver = false

  playerRadius = 18
  set Player position to (256,256)
  set Player scale so visual radius ~= playerRadius

  spawnTimer = random(spawnMin, spawnMax)

  Play BGM loop "sakura_sakura_chiptune_remix.ogg" volume 0.65
```

---

## 5) Input + Movement (Mobile-friendly)

### Controls
- Keyboard: 8 directions (WASD/arrows)
- Touch: drag vector from player to touch position (analog)

```pseudo
Every frame (dt):
  if gameOver: stop player movement

  inputVec = (0,0)

  // Keyboard contribution
  if Left:  inputVec.x -= 1
  if Right: inputVec.x += 1
  if Up:    inputVec.y -= 1
  if Down:  inputVec.y += 1

  // Touch contribution (preferred on mobile)
  if touch is down:
    drag = touchPos - playerPos
    if length(drag) > 8:
      inputVec = normalize(drag) * min(1, length(drag)/90)

  desiredVel = normalizeIfNeeded(inputVec) * playerSpeed
  playerVX = desiredVel.x
  playerVY = desiredVel.y

  playerPos += (playerVX, playerVY) * dt
```

---

## 6) Arena Boundary Physics (Circular)

Player must stay in the circular dohyo and bounce elastically when crossing edge.

```pseudo
Every frame after moving player:
  toPlayer = playerPos - arenaCenter
  dist = length(toPlayer)
  maxDist = 200 - playerRadius

  if dist > maxDist:
    n = normalize(toPlayer) // outward normal

    // Push back onto boundary
    playerPos = arenaCenter + n * maxDist

    // Reflect velocity on normal with elasticity 0.6
    v = (playerVX, playerVY)
    vn = dot(v, n)
    if vn > 0:
      vReflected = v - (1 + edgeElasticity) * vn * n
      playerVX = vReflected.x
      playerVY = vReflected.y
```

---

## 7) Spawning System

Spawn items at random **screen edge point**, then move straight at constant velocity.

### Edge spawn helper
```pseudo
function randomEdgePoint():
  side = randomInt(0,3) // 0 top,1 right,2 bottom,3 left
  if side==0: return (random(0,512), -16)
  if side==1: return (528, random(0,512))
  if side==2: return (random(0,512), 528)
  if side==3: return (-16, random(0,512))
```

### Speed by size class
- Small items: `280 px/s`
- Large items: `90 px/s`

### Level-based item scaling
```pseudo
scaleFactor = 1 + 0.12*(level-1)
// clamp visually for readability on mobile
scaleFactor = min(scaleFactor, 2.8)
```

### Spawn event
```pseudo
Every frame:
  if gameOver: return

  spawnTimer -= dt
  if spawnTimer <= 0:
    spawnOneItem()
    spawnTimer = random(spawnMin(level), spawnMax(level))
```

```pseudo
function spawnOneItem():
  p = randomEdgePoint()

  // Weighted pick by level ramp
  r = random(0,100)
  if r < GoodPct: category = GOOD
  else if r < GoodPct+BadPct: category = BAD
  else if r < GoodPct+BadPct+PufferPct: category = PUFFER
  else category = ENEMY

  // Choose subtype + size class
  if category == GOOD:
    pick apple/fish/rice with equal chance
  if category == BAD:
    pick core/skeleton/moldy with equal chance

  // size class suggestion:
  // apple/core small, fish/skeleton medium, rice/moldy/enemy/puffer large

  speed = (sizeClass == SMALL) ? 280 : 90

  // Drift generally toward arena center with tiny angle variance
  dir = normalize(arenaCenter - p)
  dir = rotate(dir, random(-18deg, +18deg))

  create object at p
  obj.vx = dir.x * speed
  obj.vy = dir.y * speed

  obj.scale = baseScaleForType * scaleFactor
  obj.itemRadius = baseRadiusForType * scaleFactor
```

### Despawn off-screen
```pseudo
If item x < -64 or x > 576 or y < -64 or y > 576:
  delete item
```

---

## 8) Collisions & Rules

Use simple circle overlap test for performance:
```pseudo
overlap(a,b) if distance(a.pos,b.pos) <= a.radius + b.radius
```

### A) Good food collision
```pseudo
On player overlaps GOOD item:
  value = 8/20/50 by subtype
  scoreLbs += value
  weightGauge = min(100, weightGauge + value)
  destroy item

  if scoreLbs >= 1010:
    challengeUnlocked = true
```

### B) Bad food collision
```pseudo
On player overlaps BAD item:
  value = 8/20/50 by subtype

  if weightGauge > 0:
    weightGauge = max(0, weightGauge - value)
  else:
    // gauge already 0 and ate bad
    lives -= 1

  destroy item
  updateHearts()

  if lives <= 0: triggerGameOver()
```

### C) Pufferfish collision
```pseudo
On player overlaps PUFFER:
  lives -= 1
  destroy puffer
  updateHearts()
  if lives <= 0: triggerGameOver()
```

### D) Enemy sumo collision (bounce only)
```pseudo
On player overlaps EnemySumoRed:
  n = normalize(playerPos - enemyPos)
  if n is zero: n = (1,0)

  // Separate bodies to avoid sticking
  penetration = playerRadius + enemyRadius - distance(player,enemy)
  if penetration > 0:
    playerPos += n * (penetration * 0.5)
    enemyPos  -= n * (penetration * 0.5)

  // Elastic bounce exchange (simple): reflect player's velocity on collision normal
  v = (playerVX, playerVY)
  vn = dot(v, n)
  if vn < 0: // heading into enemy
    vOut = v - (1 + enemyElasticity) * vn * n
    playerVX = vOut.x
    playerVY = vOut.y
```

---

## 9) Level-Up Logic

When gauge reaches full (100):

```pseudo
if weightGauge >= 100:
  level += 1
  weightGauge = 0

  // +20% player radius each level, capped at 100
  playerRadius = min(100, playerRadius * 1.2)
  applyPlayerScaleFromRadius(playerRadius)

  // bonus score
  scoreLbs += 50

  if scoreLbs >= 1010:
    challengeUnlocked = true
```

Also apply level scaling to newly spawned items (already handled by `scaleFactor`).

---

## 10) UI Events

```pseudo
Every frame:
  UI_ScoreText = scoreLbs + " lbs"

  // Weight bar 200px wide
  fillWidth = 200 * (weightGauge / 100)
  UI_WeightBarFillRed.width = fillWidth

  // Hearts
  Heart1 visible if lives >= 1
  Heart2 visible if lives >= 2
  Heart3 visible if lives >= 3
```

Top layout:
- Score top-left
- Weight bar top-center (red fill)
- Hearts top-right

---

## 11) Game Over

```pseudo
function triggerGameOver():
  gameOver = true
  stop spawning
  destroy or freeze all moving items
  stop player input

  show UI_GameOverPanel
  panel text = "Game Over\nFinal: " + scoreLbs + " lbs"
  if challengeUnlocked:
    panel text += "\nChallenge Mode Unlocked!"
```

Optional restart:
```pseudo
On tap/click when gameOver:
  restart scene
```

---

## 12) Construct/GDevelop Event Sheet Mapping (Quick)

1. **At scene start** → init vars, play BGM loop.
2. **Every tick**:
   - Read keyboard/touch vector, move player.
   - Clamp/bounce against circle arena.
   - Decrement spawn timer, spawn item when <=0.
   - Move each item by `(vx, vy) * dt`, delete off-screen.
   - Update UI text/bar/hearts.
3. **Collision groups**:
   - Player vs GoodGroup → add score + gauge.
   - Player vs BadGroup → subtract gauge or lose life if gauge 0.
   - Player vs Puffer → lose life.
   - Player vs EnemyGroup → bounce only.
4. **If weightGauge >= 100** → level up, gauge reset, radius*1.2, +50 lbs.
5. **If lives <= 0** → game over overlay with final lbs.

---

## 13) Mobile Performance Notes

- Cap concurrent items (e.g., max 35) to avoid spikes.
- Use object pooling for item instances.
- Use circle colliders only (fast math).
- Keep sprite sizes modest; atlas preferred.
- One looping BGM track only.

---

## 14) Minimal Pseudocode Loop (Single Glance)

```pseudo
init()
while running at 60fps:
  if !gameOver:
    readInput()
    movePlayer(dt)
    bouncePlayerOnArenaEdge()

    spawnTimer -= dt
    if spawnTimer <= 0: spawnOneItem(); resetSpawnTimer()

    for each item:
      item.pos += item.vel * dt
      if offscreen: destroy

    resolvePlayerItemCollisions()
    if weightGauge >= 100: levelUp()
    if lives <= 0: triggerGameOver()

  drawUI(scoreLbs, weightGauge, lives)
```

This spec matches your requested mechanics: circular dohyo, red border, level growth, weighted spawning/difficulty ramp, bounce physics, life rules, 1010-lbs unlock, and endless arcade flow.
