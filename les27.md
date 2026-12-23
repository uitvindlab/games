# Les 27: Doolhof met schatten

## Welkom! @showdialog

Hoi! Vandaag maak je een **doolhof** vol **schatten**. 🧭💰

Je ontdekker begint bij de **trap**. Ergens in het doolhof staan **zes schatkisten**. Vind ze allemaal binnen **60 seconden**!

Maar kijk uit waar je loopt: er zitten **gaten** in de vloer. Val je erin, dan moet je terug naar het begin. 🕳️

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: het doolhof @showdialog

**Wat:** Je kiest een doolhof van **tegels**: muren van baksteen en paden van gras.

**Waarom:** Door muren kun je niet heen lopen. Zo moet je echt de **weg zoeken**!

Het doolhof is groter dan het scherm. Je ziet er steeds maar een stukje van.

## Kies het doolhof

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **in** ``||loops:bij opstarten||``. Klik op het **kaartje** in het blok. Klik bovenaan op **Mijn materialen** en kies **doolhof**.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof`)
```

Kijk eens goed op de kaart. Zie je de **trap**, de **schatkisten** en de **gaten**? De bakstenen zijn **muren**.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`doolhof`)
let mySprite = sprites.create(img`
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
    `, SpriteKind.Player)
```

## Teken je ontdekker

Klik op het **grijze vakje**. Teken een **kleine** ontdekker, met een hoed, en klik op **Klaar**. 🤠

```blocks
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
```

**Belangrijk:** maak je ontdekker **klein**, ongeveer **10 pixels** breed en hoog. De gangen zijn maar **16 pixels** breed. Een grote sprite blijft steeds haken!

## Lopen

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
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
```

Je ontdekker loopt nu alle kanten op met de **pijltjes**: omhoog, omlaag, links en rechts.

## Begin bij de trap

Sleep ``||scene:plaats mySprite bovenop willekeurige||`` uit ``||scene:Scène||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het vakje en kies de **trap**.

```blocks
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
```

Er is maar **één** trap. Dus **willekeurig** is hier altijd dezelfde plek: het begin! 🪜

## De camera loopt mee

Sleep ``||scene:camera volg sprite mySprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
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
```

Nu schuift het scherm mee met je ontdekker. 🎥

## Probeer het

Loop door het doolhof met de **pijltjes**. Kun je **niet** door de muren? Loopt de camera mee?

**Tip:** een bocht om gaat het makkelijkst als je **precies** voor de gang staat.

## 🧩 Nu: schatten pakken @showdialog

**Wat:** Loop je over een **dichte** schatkist, dan gaat hij **open** en krijg je een **punt**.

**Waarom:** Een open kist is leeg. Daar kun je **geen** punt meer voor krijgen. Zo telt elke schat maar één keer!

## Als je een kist raakt

Sleep ``||scene:op sprite van type Player overlapt op location||`` uit ``||scene:Scène||`` naar een **lege plek**. Klik op het vakje en kies de **dichte schatkist**.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
})
```

**location** (Engels voor plek) is de **plek** van de kist die je raakt.

## De kist gaat open

Sleep ``||scene:zet op||`` uit ``||scene:Scène||`` **in** het nieuwe blok. Klik op het **tegelvakje** en kies de **open schatkist**. Sleep dan **location** uit de bovenkant van het blok op de plek waar **tegelkaar kolom 0 rij 0** staat.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
})
```

Nu staat er: _zet open schatkist op location_. De dichte kist wordt een **open** kist, precies op die plek. 📭

## Een punt

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onder** het vorige blok.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
```

## Ding!

Klik op ``||music:Muziek||``. Sleep ``||music:play sound ba ding in background||`` **onderaan** in het kist-blok.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
```

Bij elke schat hoor je nu een **ding**! 🔔

## Probeer het

Zoek een schatkist. Gaat hij **open**? Hoor je een **ding**? Krijg je een **punt**? En als je nog eens over de open kist loopt? 💰

## 🧩 Nu: winnen en verliezen @showdialog

**Wat:** Heb je **6 punten**, dan heb je alle schatten: je **wint**! Maar je hebt maar **60 seconden**.

**Waarom:** Met een klok wordt zoeken **spannend**. ⏱️

## Alle zes

Klik op ``||info:Info||``. Sleep ``||info:op score 100||`` naar een **lege plek**. Typ **6**.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
})
```

Wat hierin staat, gebeurt zodra je score **6** wordt.

## Gewonnen!

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het blok ``||info:op score 6||``.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## 60 seconden

Klik op ``||info:Info||``. Sleep ``||info:start aftellen 10 (s)||`` **onderaan** in ``||loops:bij opstarten||``. Typ **60**.

```blocks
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
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onScore(6, function () {
    game.gameOver(true)
})
```

Is de tijd op voordat je alle schatten hebt? Dan **verlies** je.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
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
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Probeer het

Vind je alle **6** schatten binnen 60 seconden? Lukt het niet? Dan zie je **Helaas!** 💰⏱️

## 🧩 Nu: gaten in de vloer @showdialog

**Wat:** Loop je over een **gat**, dan val je naar beneden. Je moet terug naar de **trap**, en je bent **5 seconden** kwijt.

**Waarom:** Nu moet je goed **kijken waar je loopt**. Je kunt altijd **om** een gat heen, maar dat is soms een stukje verder. 🕳️

## Als je in een gat valt

Sleep nog een ``||scene:op sprite van type Player overlapt op location||`` naar een **lege plek**. Kies in het vakje het **gat**.

```blocks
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
})
```

## Terug naar de trap

Sleep ``||scene:plaats mySprite bovenop willekeurige||`` **in** het nieuwe blok. Kies de **trap**.

```blocks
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
})
```

**Tip:** je kunt het blok uit ``||loops:bij opstarten||`` ook **dupliceren** met de rechter muisknop.

## Tijd kwijt

Sleep ``||info:verander aftellen met (s)||`` uit ``||info:Info||`` **onder** het vorige blok. Typ **-5**.

```blocks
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
})
```

**Min 5**: de klok springt **5 seconden** vooruit. Au!

## Boem!

Sleep ``||scene:cameratrilling met 4 pixels voor 500 ms||`` uit ``||scene:Scène||`` **onderaan** in het gat-blok.

```blocks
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

Het hele scherm **trilt** als je valt. 💥

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Zoek alle **6** schatten met de **pijltjes**. Pas op voor de **gaten**! 🧭

Lukt het binnen 60 seconden?

## Klaar! @showdialog

Gevonden! Je hebt een doolhof gemaakt waarin je **tegels verandert** terwijl je speelt: een dichte kist wordt een **open** kist. 🌟

In de **volgende les** komen er **sleutels**, **deuren** op slot en een **bewaker**!

🔑 **Geheime code: SCHATZOEKER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Teken in het doolhof **meer schatkisten**. Vergeet niet het getal in ``||info:op score 6||`` te veranderen!
2. Maak je ontdekker **sneller** of **langzamer** met het **plusje** in ``||controller:verplaats mySprite met knoppen||``.
3. Geef **5 extra seconden** bij elke schat. Gebruik ``||info:verander aftellen met (s)||``.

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
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
