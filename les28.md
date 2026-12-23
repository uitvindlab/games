# Les 28: Sleutels, deuren en een bewaker

## Welkom! @showdialog

Je doolhof uit **les 27** krijgt vandaag een **tweede level**: nog groter en nog spannender! 🗝️

- Er zijn **deuren op slot**. Daar kom je alleen door met een **sleutel**.
- De **sleutels** zijn rode kristallen. Elke sleutel past op **één** deur.
- In een grote zaal loopt een **bewaker** heen en weer. Raakt hij je, dan ben je een **leven** kwijt! 💂

## Je spel staat klaar

Je doolhof uit les 27 staat al in het werkveld. Speel het nog één keer. Vind je alle schatten?

## 🧩 Nu: het nieuwe doolhof @showdialog

**Wat:** Je kiest **doolhof2**. Dat is alvast voor je klaargezet.

**Waarom:** Hierin staan de **deuren** en **sleutels** al. Jij gaat ze laten **werken**!

## Kies doolhof2

Klik op het **kaartje** in het blok ``||scene:zet tegelkaart op||``. Klik op **Mijn materialen** en kies **doolhof2**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
```

Kijk goed op de kaart. Zie je de twee **deuren met een slot**, de twee **rode kristallen** en de **grote zaal** in het midden?

## Probeer het

Loop naar een deur. Je kunt er **niet** door: een deur op slot is een **muur**. En de rode kristallen? Daar loop je gewoon overheen. Er gebeurt nog niks. 🔒

## 🧩 Nu: sleutels verzamelen @showdialog

**Wat:** Loop je over een rood kristal, dan **verdwijnt** het en heb je een **sleutel** erbij.

**Waarom:** Met een sleutel maak je straks een deur open.

De computer **telt** je sleutels in een variabele: **sleutels**. 🔑

## Een doosje voor sleutels

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Noem hem **sleutels**. Sleep ``||variables:stel sleutels in op 0||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
```

Aan het begin heb je **0** sleutels.

## Als je een kristal raakt

Sleep ``||scene:op sprite van type Player overlapt op location||`` uit ``||scene:Scène||`` naar een **lege plek**. Kies in het vakje het **rode kristal**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
})
```

## Het kristal is weg

Sleep ``||scene:zet op||`` **in** het nieuwe blok. Kies in het tegelvakje het **gras**. Sleep **location** op **tegelkaar kolom 0 rij 0**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
})
```

Het kristal wordt **gras**. Zo kun je het maar **één keer** pakken.

## Een sleutel erbij

Sleep ``||variables:verander sleutels met 1||`` uit ``||variables:Variabelen||`` **onder** het vorige blok.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
})
```

**Let op:** in de hint zie je ``||variables:stel sleutels in op 0||`` vanaf nu **niet** meer. Laat dat blok gewoon in ``||loops:bij opstarten||`` staan: het hoort erbij!

## Een geluidje

Klik op ``||music:Muziek||``. Sleep ``||music:play sound ba ding in background||`` **onderaan** in het kristal-blok. Klik op **ba ding** en kies **power up**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
```

Zo **hoor** je dat je een sleutel hebt. 🔑🎵

## 🧩 Nu: de deur gaat open @showdialog

**Wat:** Loop je tegen een deur **en** heb je een sleutel? Dan gaat de deur **open**, en ben je die sleutel kwijt.

**Waarom:** Zo moet je eerst een sleutel **zoeken** voordat je verder kunt!

De computer stelt daarvoor **twee vragen**, de ene **in** de andere:

1. Is de muur die je raakt een **deur op slot**?
2. Zo ja: heb je **meer dan 0** sleutels?

Alleen als het antwoord **twee keer ja** is, gaat de deur open. 🚪

## Als je tegen een muur loopt

Sleep ``||scene:op sprite van type Player botst tegen muur op location||`` uit ``||scene:Scène||`` naar een **lege plek**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
})
```

Dit blok doet iets als je ontdekker tegen **een muur** loopt. **location** is de plek van die muur.

## Vraag 1

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan||`` **in** het nieuwe blok.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (true) {
    }
})
```

## Is het een deur?

Sleep ``||scene:tegel op location is||`` uit ``||scene:Scène||`` op het woord **waar**. Sleep **location** uit de bovenkant van het muur-blok op **tegelkaar kolom 0 rij 0**. Kies in het tegelvakje de **deur op slot**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
    }
})
```

Nu staat er: _als tegel op location is deur op slot_. Gewone bakstenen doen dus **niks**.

## Vraag 2

Sleep nog een ``||logic:als waar dan||`` **in** het eerste **als**-blok.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (true) {
        }
    }
})
```

Het tweede **als** staat **binnen** het eerste. De tweede vraag komt dus alleen als het antwoord op de eerste **ja** is.

## Groter dan

Sleep ``||logic:0 < 0||`` op **waar** in het **tweede** als-blok. Klik op **<** en kies **>**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (0 > 0) {
        }
    }
})
```

**>** betekent **groter dan**.

## Heb je sleutels?

Sleep het blokje ``||variables:sleutels||`` op de **eerste 0**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
        }
    }
})
```

Nu staat er: _als sleutels > 0_. Dus: **als je minstens één sleutel hebt**.

## Een open deur

Sleep ``||scene:zet op||`` **in** het tweede **als**-blok. Kies de **open deur**. Sleep **location** op **tegelkaar kolom 0 rij 0**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        }
    }
})
```

Nu **zie** je een open deur. Maar je kunt er nog niet door...

## Geen muur meer

Sleep ``||scene:zet muur UIT op location||`` uit ``||scene:Scène||`` **onder** het vorige blok. Sleep **location** op **tegelkaar kolom 0 rij 0**. Laat **UIT** staan.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
        }
    }
})
```

**Waarom?** Een tegel kan een **muur** zijn, ook als hij er als een open deur uitziet. Met **muur UIT** kun je er echt **door**.

## Sleutel kwijt

Sleep ``||variables:verander sleutels met 1||`` **onder** het vorige blok. Typ **-1**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
```

De sleutel zit nu in het **slot**. Je hebt er één minder.

## Probeer het

Pak een **rood kristal** en loop tegen een deur. Gaat hij **open**? En zonder sleutel blijft hij **dicht**? 🔑🚪

**Tip:** achter de eerste deur ligt de **tweede** sleutel.

## 🧩 Nu: de bewaker @showdialog

**Wat:** In de grote zaal loopt een **bewaker** heen en weer. Raakt hij je, dan ben je een **leven** kwijt en moet je terug naar de **trap**.

**Waarom:** Nu moet je het goede **moment** kiezen om langs te glippen! 💂

De bewaker begint op de tegel met **mos**, links in de zaal.

## Een bewaker

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een nieuwe variabele **bewaker**. Klik op **Player** en kies **Enemy**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Enemy)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
```

## Teken de bewaker

Klik op het **grijze vakje** van **bewaker**. Teken een bewaker met een helm, en klik op **Klaar**. 💂

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
```

**Tip:** maak hem niet groter dan **14 pixels**. Dan past hij precies in de gang van de zaal.

## Naar de zaal

Klik op ``||scene:Scène||``. Sleep ``||scene:plaats mySprite bovenop willekeurige||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bewaker**. Kies in het vakje de tegel met **mos**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
```

## Heen en weer

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bewaker**. Typ **0** bij vy.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
```

**vx 50** is naar **rechts**, **vy 0** is niet omhoog of omlaag.

## Omkeren bij de muur

Sleep ``||sprites:stel mySprite in op botsen tegen muur AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bewaker**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
bewaker.setBounceOnWall(true)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
```

Botst de bewaker tegen de muur, dan **keert hij om**. Zo loopt hij steeds **heen en weer**. ↔️

## Probeer het

Loop naar de grote zaal. Loopt de bewaker heen en weer? Hij doet je nog **niks**...

## Als de bewaker je raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
bewaker.setBounceOnWall(true)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Een leven eraf

Klik op ``||info:Info||``. Sleep ``||info:verander leven met -1||`` **in** het nieuwe overlap-blok.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
bewaker.setBounceOnWall(true)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
})
```

## Terug naar de trap

Sleep ``||scene:plaats mySprite bovenop willekeurige||`` **onder** het vorige blok. Laat **mySprite** staan, en kies de **trap**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
bewaker.setBounceOnWall(true)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
})
```

**Waarom?** Anders blijft de bewaker je raken, en ben je in een tel al je levens kwijt.

## Drie levens

Sleep ``||info:zet leven op 3||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
})
```

Zijn al je levens op? Dan zie je **Helaas!**, net als wanneer de tijd op is.

## Meer tijd

Zoek in ``||loops:bij opstarten||`` het blok ``||info:start aftellen 60 (s)||``. Typ **120**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof2`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(120)
game.setGameOverMessage(false, "Helaas!")
let sleutels = 0
let bewaker = sprites.create(img`
    . . . . b b b b b b . . . .
    . . . b b b b b b b b . . .
    . . b b 2 2 2 2 2 2 b b . .
    . . b b f f f f f f b b . .
    . . b b f 2 f f 2 f b b . .
    . . b b f f f f f f b b . .
    . . . b b b b b b b b . . .
    . . c b b b b b b b b c . .
    . c c b b b b b b b b c c .
    . c b b c b b b b c b b c .
    . c . b b b b b b b b . c .
    . . . b b b . . b b b . . .
    . . . c c . . . . c c . . .
    . . c c c . . . . c c c . .
    `, SpriteKind.Enemy)
tiles.placeOnRandomTile(bewaker, sprites.dungeon.floorLightMoss)
bewaker.setVelocity(50, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.collectibleRedCrystal, function (sprite, location) {
    tiles.setTileAt(location, sprites.castle.tileGrass1)
    sleutels += 1
    music.play(music.melodyPlayable(music.powerUp), music.PlaybackMode.InBackground)
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        if (sleutels > 0) {
            tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
            tiles.setWallAt(location, false)
            sleutels += -1
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
})
```

Dit doolhof is **groter**, met deuren en sleutels. Daarom krijg je **2 minuten**. ⏱️

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Zoek de **sleutels**, open de **deuren**, ontwijk de **bewaker** en pak alle **6** schatten! 🗝️💰💂

## Klaar! @showdialog

Wat een avontuur! Je hebt **een vraag in een vraag** gemaakt, en tegels laten veranderen van **muur** naar **open deur**. 🌟

🔑 **Geheime code: SLOTENMAKER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Zet in **doolhof2** een **derde deur** met een extra rood kristal.
2. Maak de bewaker **sneller**, of geef hem een **tweede** bewaker als maatje.
3. Laat je ontdekker **Au!** zeggen als de bewaker hem raakt. Zoek ``||sprites:mySprite zeg :)||``.

```template
tiles.setCurrentTilemap(tilemap`doolhof`)
let mySprite = sprites.create(img`
    . . . e e e e . . .
    . . e e e e e e . .
    . e e e e e e e e .
    . . . d d d d . . .
    . . . f d d f . . .
    . . . d d d d . . .
    . . 7 7 7 7 7 7 . .
    . d 7 7 7 7 7 7 d .
    . . . 7 7 7 7 . . .
    . . . e . . e . . .
    . . . f . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
scene.cameraFollowSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardHole, function (sprite, location) {
    tiles.placeOnRandomTile(mySprite, sprites.dungeon.stairNorth)
    info.changeCountdownBy(-5)
    scene.cameraShake(4, 500)
})
```

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "doolhof": {
        "id": "doolhof",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxNTAwMGYwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDUwMTA2MDYwNjA2MDYwNjA2MDYwNjA2MDYwMTA2MDYwMzA2MDYwMTAxMDYwMTA2MDEwMTAxMDIwMTAxMDEwMTAxMDYwMTA2MDEwMTAxMDYwMTAxMDYwMTA2MDYwNjAxMDYwMTAzMDYwNjA2MDYwMzA2MDYwNjAxMDYwMTAxMDYwMTA2MDEwNjAxMDYwMTAxMDEwMTAxMDEwMTAxMDEwNjAxMDYwMTAxMDYwMTA2MDYwMzAxMDYwNjA2MDYwNjAxMDYwNjA2MDEwNjAxMDYwMTAxMDYwMTAxMDEwMTAxMDEwMTA2MDEwNjAxMDYwMTA2MDEwNjAxMDYwMTAxMDYwNjA2MDYwNjA2MDYwMTA2MDYwMjAxMDYwMTA2MDIwNjA2MDYwMTAxMDEwMTAxMDEwNjAxMDYwMTA2MDEwMTAxMDYwMTAxMDEwMTAxMDYwMTAxMDYwNjA2MDYwNjAxMDYwMTA2MDYwNjA2MDYwMTA2MDYwNjAxMDYwMTAxMDYwMTAxMDEwMTAxMDYwMTAxMDEwNjAxMDYwMTA2MDEwNjAxMDYwMTAxMDYwNjA2MDEwNjA2MDYwMTA2MDYwNjAxMDYwNjA2MDEwNjAxMDYwMTAxMDYwMTA2MDEwNjAxMDEwMTA2MDEwMTAxMDYwMTAxMDEwNjAxMDYwMTAxMDMwMTA2MDYwNjA2MDYwNjA2MDEwNjA2MDYwNjAzMDEwNjA2MDYwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMDAwMDAwMDAwMDAyMDAwMDAyMDAyMDIyMjAyMjIyMjAyMDIyMjAyMjIyMDAwMjAyMDAwMDAwMDAwMjAyMDAyMDIwMjAyMjIyMjIyMjIwMjAyMjIyMDAwMjAwMDAwMjAwMDIwMjAyMDAyMjIyMjIyMDIwMjAyMDIwMjAyMjIwMDAwMDAyMDAwMjAyMDAwMDAyMDIyMjIwMjAyMDIyMjAyMjIyMjAyMjIwMDAwMjAyMDAwMDAyMDAwMjAyMDAyMjIyMjAyMjIwMjAyMDIwMjAyMjIwMDIwMDAyMDAwMjAwMDIwMjAyMDAyMDIwMjIyMDIyMjAyMjIwMjAyMjIyMDAwMDAwMDIwMDAwMDIwMDAyMDIyMjIyMjIyMjIyMjIyMjIyMjIyMDI=",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.hazardHole",
            "sprites.dungeon.chestClosed",
            "sprites.dungeon.chestOpen",
            "sprites.dungeon.stairNorth",
            "sprites.castle.tileGrass1"
        ],
        "displayName": "doolhof"
    },
    "doolhof2": {
        "id": "doolhof2",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxOTAwMGYwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwOTAxMGEwYTBhMGEwYTBhMGEwYTBhMGEwYTAzMGEwMTBhMGEwYTBhMGEwYTBhMDEwMTBhMDEwYTAxMDEwMTAxMDEwMTAxMGEwMTAxMDEwYTAxMGEwMTBhMDEwYTAxMGEwMTAxMGEwMTBhMGEwYTBhMDgwMTBhMGEwYTAxMGEwYTBhMDEwYTAxMDIwMTBhMGEwYTAxMDEwYTAxMDEwMTAxMDEwMTAxMGEwMTAxMDEwYTAxMDEwMTBhMDEwYTAxMGEwMTBhMDEwMTBhMDEwYTBhMGEwYTBhMGEwYTAxMGEwYTBhMDEwNDAxMGEwMTA0MDEwYTBhMDQwMTAxMGEwMTBhMDEwYTAxMGEwMTBhMGEwYTBhMGEwYTBhMDEwYTAxMGEwMTAxMDEwYTAxMDEwYTAxMGEwMTBhMDEwYTAxMDUwYTBhMGEwYTBhMGEwMTBhMDEwYTBhMDQwMTBhMDEwMTBhMDEwYTAxMGEwMTAxMDEwYTBhMGEwYTBhMGEwYTAxMDEwMTAxMDEwYTAxMGEwMTAxMGEwYTBhMDEwYTBhMGEwMTA0MDEwYTAxMGEwYTBhMDEwYTBhMGEwMTBhMDEwNDAxMDEwMTAxMDEwMTAxMDEwYTAxMDEwMTBhMDEwMTAxMGEwMTA4MDEwYTAxMGEwMTAxMDEwMTBhMGEwMzBhMGEwYTBhMGEwYTAxMGEwMTBhMGEwYTAxMGEwMTBhMDEwYTBhMGEwMTAxMGEwMTAxMDEwYTAxMDEwMTBhMDEwYTAxMGEwMTAxMDEwMjAxMGEwMTAxMDEwYTAxMDEwYTBhMGEwYTBhMGEwYTBhMGEwYTBhMDEwYTBhMGEwYTBhMDEwYTBhMGEwYTBhMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjAwMDAwMDAwMDAwMDAyMDAwMDAwMDIwMDIwMjIyMjIyMjAyMjIwMjAyMDIwMjAyMjIyMDAwMDAyMDAwMjAwMDIwMjAyMjAwMjAwMjIyMjIyMjAyMjIwMjIyMDIwMjAyMDIyMjIwMDAwMDAwMjAwMDIwMjAyMDIwMDAyMDAyMDIwMjAyMDIwMDAwMDAwMjAyMjIwMjIyMjAyMDIwMjAwMDAwMDAyMDIwMDAyMDIwMDIwMjAyMjIwMjAwMDAwMDIyMjIwMjAyMjIwMDIwMDAyMDIwMjAwMDIwMDAyMDIwMjAyMjIyMjIwMjIyMDIyMjAyMDIwMjAyMjIyMjAwMDAwMDAwMjAyMDAwMjAyMDIwMDAyMDAyMjIwMjIyMDIwMjAyMjIyMjAyMjIwMjIyMDAwMDAwMDAwMDIwMDAwMDIwMDAwMDIwMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMDI=",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorLockedNorth",
            "sprites.dungeon.hazardHole",
            "sprites.dungeon.chestClosed",
            "sprites.dungeon.floorLightMoss",
            "sprites.dungeon.chestOpen",
            "sprites.dungeon.doorOpenNorth",
            "sprites.dungeon.collectibleRedCrystal",
            "sprites.dungeon.stairNorth",
            "sprites.castle.tileGrass1"
        ],
        "displayName": "doolhof2"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
