# Les 6: Naar het volgende level

## Welkom! @showdialog

Je springspel past nu op **één scherm**. Vandaag wordt het een **echte wereld**! 🌍

Je held loopt een **lang level** door en de camera loopt mee. Munten verstoppen zich bij de **struikjes**. Haal je de **schatkist**, dan ga je naar **level 2**. En vind je daar de **deur**, dan heb je gewonnen! 🚪

## Je spel staat klaar

Je spel uit les 5 staat al in het werkveld. Klik eens op het **kaartje** in het blok ``||scene:zet tegelkaart op||``. Klik bovenaan op **Mijn materialen**. Zie je **level1** en **level2**? Die zijn alvast voor je klaargezet. Klik op het **kruisje** om terug te gaan.

## 💡 Wat is een level? @showdialog

Een **level** is één stuk van je spel, met een eigen speelveld. 🗺️

Haal je het einde, dan ga je naar het **volgende level**. Dat is vaak net wat moeilijker. Zo blijft een spel spannend!

In je spel is elk level een **tegelkaart**.

## Level 1

Klik op het kaartje in ``||scene:zet tegelkaart op||``. Klik op **Mijn materialen** en kies **level1**.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
munt.setPosition(randint(10, 150), randint(10, 110))
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    munt.setPosition(randint(10, 150), randint(10, 110))
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

**Tip:** level1 is **breder** dan het scherm. Je ziet er straks maar een stukje van.

## Probeer het

Loop naar **rechts**. Hé, je held blijft aan de rand van het scherm hangen! De rest van het level zie je niet. Dat lossen we op. 🎥

## 🧩 Nu: de camera loopt mee @showdialog

**Wat:** De camera **volgt** je held.

**Waarom:** Dan zie je altijd waar je bent, ook in een heel lang level.

## Camera volgt

Klik op ``||scene:Scène||``. Sleep ``||scene:camera volg sprite mySprite||`` **onder** het blok ``||scene:zet tegelkaart op||``.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
munt.setPosition(randint(10, 150), randint(10, 110))
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    munt.setPosition(randint(10, 150), randint(10, 110))
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

Nu schuift het scherm mee met je held, net als een cameraman die achter je aan loopt. 🎬

## Probeer het

Loop naar **rechts** en spring over de plankjes. Loopt de camera mee? Zie je de **schatkist** aan het eind? 🧰

Waar zijn de munten? Die verschijnen nog steeds alleen in het **begin** van het level. Soms zelfs **in** een plankje!

## 🧩 Nu: munten bij de struikjes @showdialog

**Wat:** Een munt komt op een **willekeurig struikje** te staan.

**Waarom:** De struikjes staan overal in het level, en altijd op iets waar je kunt staan. Zo kun je elke munt pakken.

## Munt op een struikje

Sleep ``||scene:plaats mySprite bovenop willekeurige||`` uit ``||scene:Scène||`` **onder** het blok ``||sprites:verplaats munt naar x y||`` in ``||loops:bij opstarten||``. Kies bij **mySprite** de **munt**. Klik op het vakje en kies het **struikje**.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
munt.setPosition(randint(10, 150), randint(10, 110))
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    munt.setPosition(randint(10, 150), randint(10, 110))
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

**Tip:** het struikje zit in **Mijn materialen**, omdat het al in je levels staat.

## Weg met het oude blok

Sleep het blok ``||sprites:verplaats munt naar x y||`` uit ``||loops:bij opstarten||`` naar de **Gereedschapskist** links. Dan is het weg.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    munt.setPosition(randint(10, 150), randint(10, 110))
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

**Waarom weg?** Het nieuwe blok doet het al beter. Twee blokken die allebei de munt neerzetten, dat is dubbel.

## Ook bij het pakken

Kijk in het munt-blok (``||sprites:op sprite overlapt met otherSprite van type Food||``). Daar staat **ook** een ``||sprites:verplaats munt naar x y||``. Zet daar ook een ``||scene:plaats munt bovenop willekeurige struikje||`` onder.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    munt.setPosition(randint(10, 150), randint(10, 110))
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

**Tip:** klik met de rechtermuisknop op het blok uit de vorige stap en kies **Dupliceren**. Dan hoef je het struikje niet opnieuw te kiezen.

## En weg met dat oude blok

Sleep ook hier het blok ``||sprites:verplaats munt naar x y||`` naar de Gereedschapskist.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

## Probeer het

Loop door het level. Staat de munt nu bij een **struikje**? Pak hem en kijk waar de volgende verschijnt. 🌿

## Het spook vliegt ver weg

Zoek het spook-blok (``||sprites:op sprite overlapt met otherSprite van type Enemy||``). Daarin staat ``||sprites:verplaats spook naar x 150 y 100||``. Typ bij x **400** en bij y **0**.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

**Waarom?** Pakt het spook je, dan begin je weer links. Bij x 150 stond het spook dan **meteen weer** in je pad. Nu vliegt het naar **rechtsboven** in het level, ver weg. Zo heb je even tijd om te ontsnappen. 👻

## 💡 Een tegel raken @showdialog

Je kent al ``||sprites:overlapt||``: twee sprites die elkaar raken. Maar je kunt ook een **tegel** raken!

**Wat:** Raak je de **schatkist**, dan ga je naar **level 2**.

**Waarom:** Zo heeft je spel een **doel**. Je wilt naar het einde!

## Als je de kist raakt

Sleep ``||scene:op sprite van type Player overlapt op location||`` uit ``||scene:Scène||`` naar een **lege plek**. Klik op het vakje en kies de **schatkist**.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
})
```

**Wat doet dit blok?** Wat erin staat, gebeurt als je held een schatkist-tegel raakt.

## Naar level 2

Sleep ``||scene:zet tegelkaart op||`` **in** het nieuwe blok. Klik op het kaartje, ga naar **Mijn materialen** en kies **level2**.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
})
```

**Waarom hier?** Het nieuwe level komt pas als je de kist raakt.

## Terug naar het begin

Sleep ``||sprites:verplaats mySprite naar x y||`` onder het tegelkaart-blok. Typ **20** bij x en **90** bij y.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
})
```

**Waarom?** Anders sta je in level 2 meteen aan het **eind**. Nu begin je links, bij x 20.

## Een nieuwe munt

Zet ``||scene:plaats munt bovenop willekeurige struikje||`` **onderaan** in het kist-blok. Dupliceren mag weer!

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
})
```

**Waarom?** De munt stond in level 1. Nu krijgt hij een plekje in **level 2**.

## Probeer het

Loop naar de schatkist. Kom je in **level 2**? Dat ziet er anders uit! 🎉

## 🧩 Nu: de deur is het einde @showdialog

**Wat:** In level 2 staat aan het eind een **deur**. Raak je die, dan **win** je!

**Waarom:** Elk spel heeft een einde nodig. Nu kun je echt **winnen** door te spelen, niet alleen door de klok.

## Als je de deur raakt

Sleep nog een ``||scene:op sprite van type Player overlapt op location||`` naar een lege plek. Kies in het vakje de **deur**.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.doorOpenNorth, function (sprite, location) {
})
```

**Tip:** zie je de deur niet bij **Mijn materialen**? Kijk dan bij **Gallerij**, bij de tegels van de kerker (**Dungeon**).

## Gewonnen!

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **in** het deur-blok.

```blocks
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`level1`)
scene.cameraFollowSprite(mySprite)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.castle.shrub)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.doorOpenNorth, function (sprite, location) {
    game.gameOver(true)
})
```

## Speel!

Klik op het **rondje met het pijltje** en speel het hele spel. Level 1, de schatkist, level 2, de deur! 🏆

## Klaar! @showdialog

Je spel heeft nu **twee levels**, een **camera** die meeloopt en een echt **einde**! 🌟

🔑 **Geheime code: SCHATKAART**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Open **level2** en zet er **meer struikjes** in. Let op: zet ze op een steen!
2. Zet in level 2 ook een **schatkist**. Wat gebeurt er als je die raakt?
3. Maak een ``||scene:op sprite van type Player overlapt op location||`` met **lava**. Raak je de lava, dan **verlies** je een leven!

```template
let mySprite = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 150, 0)
mySprite.setStayInScreen(true)
mySprite.ay = 500
scene.setBackgroundColor(7)
tiles.setCurrentTilemap(tilemap`speelveld`)
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
munt.setPosition(randint(10, 150), randint(10, 110))
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.setGameOverMessage(false, "Helaas!")
info.setLife(3)
let spook = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
spook.setPosition(150, 100)
let spookSnelheid = 40
spook.follow(mySprite, spookSnelheid)
spook.setFlag(SpriteFlag.GhostThroughWalls, true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    munt.setPosition(randint(10, 150), randint(10, 110))
    info.changeCountdownBy(2)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(150, 100)
})
info.onLifeZero(function () {
    game.gameOver(false)
})
game.onUpdateInterval(5000, function () {
    spookSnelheid += 10
    spook.follow(mySprite, spookSnelheid)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.isHittingTile(CollisionDirection.Bottom)) {
        mySprite.vy = -250
    }
})
```

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "speelveld": {
        "id": "speelveld",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAwYTAwMDgwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDEwMTAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMTAxMDEwMTAxMDEwMTAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDIyMjIwMDAwMDAwMDAwMDAwMDAwMDAwMDIwMjIwMjAwMDAwMDAwMDAwMDAwMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorOpenNorth",
            "sprites.dungeon.chestClosed",
            "sprites.castle.shrub"
        ],
        "displayName": "speelveld"
    },
    "level1": {
        "id": "level1",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxZTAwMDgwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMDAwMDQwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMTAxMDEwMDAwMDAwMDAwMDAwMDAxMDEwMTAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMDAwMDQwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDEwMTAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDQwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMzAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAyMjIyMDAwMDAwMjAyMjAyMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAyMjAyMDAwMDAwMjAyMjAwMDAwMDIwMjIwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorOpenNorth",
            "sprites.dungeon.chestClosed",
            "sprites.castle.shrub"
        ],
        "displayName": "level1"
    },
    "level2": {
        "id": "level2",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxZTAwMDgwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDQwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDEwMTAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDA0MDAwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMDAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMDAwMDAwNDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwNDAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMjAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMjAyMjAwMDAwMDIwMjIwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAyMjAyMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMjIwMjAwMDAwMDIwMjIwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDIwMjIwMDIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorOpenNorth",
            "sprites.dungeon.chestClosed",
            "sprites.castle.shrub"
        ],
        "displayName": "level2"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
