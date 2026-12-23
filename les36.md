# Les 36: Een spel in JavaScript

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

In les 35 heb je JavaScript **gelezen** en **veranderd**. Vandaag **schrijf** je zelf een spel, helemaal in JavaScript! 💻

Het spel heet **Ruimtestenen**. Je vliegt met een raket tussen vallende stenen. Hoe langer je het volhoudt, hoe meer punten. Haal je **30** punten, dan win je! 🚀

## Zo werkt deze les @showdialog

Het werkveld is **leeg**. In elke stap typ je **één regel**. Typ hem **precies** over: hoofdletters, punten en haakjes tellen allemaal mee!

**Handige trucs:**
- ⌨️ Typ een paar letters, en kies uit het **lijstje**. Druk op **Enter** om te kiezen.
- 🔴 Een **rood kronkellijntje**? Dan is er een typfoutje. Vergelijk je regel met de code in het **lampje** 💡.
- ↩️ **Ctrl + Z** maakt je laatste verandering ongedaan.

## Een opmerking

Klik in het lege werkveld. Typ deze regel:

`// Ruimtestenen: mijn eerste JavaScript-spel`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
```

Een regel die begint met **//** is een **opmerking**. De computer slaat hem over. Hij is voor **mensen** die je code lezen. ✍️

## De ruimte

Druk op **Enter** voor een nieuwe regel. Typ `scene.` en kies **setBackgroundColor** in het lijstje. Typ tussen de haakjes **15**.

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
```

**15** is **zwart**: de kleur van de ruimte. Hetzelfde als het blok ``||scene:zet achtergrondkleur op||``.

## Je raket

Typ op een nieuwe regel:

`let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
```

**let schip** maakt een variabele **schip**. `sprites.space.spaceRedShip` is een **kant-en-klaar** plaatje van een rode raket. Typ `sprites.space.` en kijk welke plaatjes er nog meer zijn!

## Besturen

Typ op een nieuwe regel: `controller.moveSprite(schip)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
```

Nu kun je de raket besturen met de **pijltjes**. Klik op de **startknop** ▶ van de spelcomputer en probeer het maar!

## In beeld blijven

Typ: `schip.setStayInScreen(true)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
```

**true** is Engels voor **waar**. Het is hetzelfde als **AAN** in het blok.

## Drie levens

Typ: `info.setLife(3)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
```

## Een Nederlands einde

Typ: `game.setGameOverMessage(false, "Helaas!")`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
```

**false** betekent **niet waar**: dit is het bericht als je **verliest**.

## 💡 Een blok met een bek @showdialog

Sommige blokken hebben een **bek**: daar gaan andere blokken **in**. Zoals ``||game:bij spel update elke 500 ms||``.

In JavaScript ziet dat er zo uit:

```
game.onUpdateInterval(600, function () {
    ...
})
```

Alles **tussen** `{` en `})` zit in de bek. Die regels springen **4 spaties in**. Zo zie je meteen wat erbij hoort. De editor doet dat inspringen meestal **vanzelf**.

## Steeds opnieuw

Typ op een nieuwe regel: `game.onUpdateInterval(600, function () {` en druk op **Enter**.

Staat er nu ook al een `})` onder? Zo niet, typ hem dan zelf.

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
})
```

Wat in deze bek staat, gebeurt elke **600 ms**: iets meer dan een halve seconde.

## Een steen

Klik op de lege regel **in** de bek. Typ:

`let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
})
```

Een **projectiel** vliegt vanzelf. **0** is vx (niet opzij) en **70** is vy (naar beneden). 🪨

## Ergens bovenaan

Druk op **Enter** en typ: `steen.x = randint(0, 160)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
})
```

**randint** kiest een **willekeurig** getal, net als ``||math:kies willekeurig||``. Het **=**-teken betekent hier: _maak gelijk aan_. Dus: de x van de steen wordt een willekeurig getal.

## Een vijand

Druk op **Enter** en typ: `steen.setKind(SpriteKind.Enemy)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
```

## Probeer het

Vallen er **stenen** uit de lucht? Ze doen nog niks als ze je raken...

## Als een steen je raakt

Klik **onder** de laatste `})` en typ:

`sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {`

Druk op **Enter**. Staat de `})` er nog niet onder? Typ hem dan zelf.

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

Dit is het blok ``||sprites:op sprite van type Player overlapt met otherSprite van type Enemy||``.

## Weg met de steen

Typ **in** de bek: `sprites.destroy(otherSprite)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Au!

Druk op **Enter** en typ: `info.changeLifeBy(-1)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Klap!

Druk op **Enter** en typ: `scene.cameraShake(4, 300)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
```

Het scherm **trilt** 4 pixels, 300 ms lang. 💥

## Punten voor volhouden

Klik **onder** de laatste `})`. Typ `game.onUpdateInterval(1000, function () {` en druk op **Enter**.

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
})
```

## Elke seconde een punt

Typ **in** de nieuwe bek: `info.changeScoreBy(1)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
```

Hoe langer je het volhoudt, hoe meer **punten**!

## Bij 30 punten

Klik weer **onder** de laatste `})`. Typ `info.onScore(30, function () {` en druk op **Enter**.

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
})
```

## Gewonnen

Typ **in** de bek: `game.gameOver(true)`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
    game.gameOver(true)
})
```

## Gewonnen!

Klik aan het **eind** van de regel `game.setGameOverMessage(false, "Helaas!")` en druk op **Enter**. Typ:

`game.setGameOverMessage(true, "Gewonnen!")`

```typescript
// Ruimtestenen: mijn eerste JavaScript-spel
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
    game.gameOver(true)
})
```

Bij het einde zie je ook je **Score**: Engels voor je **punten**.

## Speel!

Ontwijk de stenen met de **pijltjes**. Houd je het **30 seconden** vol? 🚀🪨

Na de les: open je spel bij je **projecten** en klik bovenaan op **Blokken**. Daar staat jouw getypte spel als **blokken**!

## Klaar! @showdialog

Knap! Je hebt een **heel spel** getypt in **JavaScript**. Je kent nu `let`, de **punt**, de haakjes, en de **bek** met `{` en `}`. Echte programmeurs werken precies zo! 💻🌟

🔑 **Geheime code: PROGRAMMEUR**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak het moeilijker: zet de **600** op **400**.
2. Kies een ander schip: typ `sprites.space.` en probeer **spaceGreenShip**.
3. Laat ook een **grote** steen vallen: kopieer het hele `onUpdateInterval`-stuk en gebruik `spaceAsteroid0`.
