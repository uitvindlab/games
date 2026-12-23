# Les 5: Springen

## Welkom! @showdialog

Tot nu toe keek je **van boven** op je spel. Vandaag kijk je **van opzij**. 👀

Je held krijgt **zwaartekracht**: hij valt naar beneden. Er komt een **vloer** met **plankjes**, en met knop **A** kun je **springen**! 🦘

Zo maak je van je spel een echt **springspel**.

## Je spel staat klaar

Je spel uit les 4 staat al in het werkveld. Speel het nog één keer zoals het nu is. Straks ziet het er heel anders uit!

## 🧩 Nu: van opzij kijken @showdialog

**Wat:** Je held loopt alleen nog **naar links en rechts**.

**Waarom:** In een springspel kijk je van opzij. Omhoog ga je niet door te lopen, maar door te **springen**.

## Alleen opzij

Typ in het blok ``||controller:verplaats mySprite met knoppen||`` bij **vy** het getal **0**.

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
scene.setBackgroundColor(7)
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
```

**Weet je nog?** **vy** is de snelheid omhoog en omlaag. Met **0** doen de pijltjes omhoog en omlaag niks meer.

## Probeer het

Druk op de pijltjes. Loopt je held nog **opzij**? En gebeurt er niks bij **omhoog** en **omlaag**? 👍

## 💡 Wat is zwaartekracht? @showdialog

Laat je een bal los, dan **valt** hij naar beneden. Dat komt door **zwaartekracht**. 🍎

Een computer kent geen zwaartekracht. Die moet jij erin zetten! Je geeft je sprite een **versnelling naar beneden**. Dat heet **ay**: de versnelling in de **y**-richting.

Hoe groter het getal, hoe harder hij valt.

## Zwaartekracht

Sleep ``||sprites:stel mySprite x in op 0||`` uit ``||sprites:Sprites||`` **onder** het blok ``||sprites:blijf in het scherm||``. Klik op **x** en kies **ay (versnelling y)**.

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
mySprite.ay = 0
scene.setBackgroundColor(7)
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
```

**Let op:** kies echt **ay**, met een **a**. Niet **y** en niet **vy**.

## Hoe sterk?

Typ in dat blok het getal **500**.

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
```

**Waarom 500?** Dan valt je held lekker snel, net als in echte springspellen. Probeer later maar eens 100 of 1000!

## Probeer het

Kijk naar de spelcomputer. Valt je held naar **beneden**? Hij blijft onderaan staan, op de rand van het scherm. 🪂

## 💡 Wat is een tegelkaart? @showdialog

Een **tegelkaart** is een speelveld van **vierkante tegels**, net als een vloer met tegels. 🧱

Elke tegel kan iets anders zijn: steen, gras, water... En een tegel kan een **muur** zijn. Door een muur kan je held niet heen. Daar kan hij **op staan**!

**Wat:** Je zet een tegelkaart neer met een **vloer** en twee **plankjes**.

**Waarom:** Zonder iets om op te staan, valt er niks te springen.

## Een tegelkaart

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **onder** het blok ``||scene:zet achtergrondkleur op||``.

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
```

In de tip zie je al een kaart in het blok. Die kies je in de volgende stap.

## Kies de kaart

Klik op het **grijze vakje** in het blok. Klik bovenaan op **Mijn materialen** en kies de kaart **speelveld**. Klik daarna op **Klaar**.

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
```

**Tip:** je kunt de kaart ook zelf aanpassen. Klik op een baksteen en teken nieuwe plankjes. Laat de vloer wel liggen!

## Probeer het

Zie je de **bakstenen**? Je held staat nu op de **vloer**. Loop eens onder een plankje door. 🧱

## 🧩 Nu: springen @showdialog

**Wat:** Druk je op **A**, dan springt je held omhoog.

**Waarom:** Dan kun je op de plankjes komen, en bij de munten die hoog zweven.

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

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
})
```

**Wat doet dit blok?** Wat erin staat, gebeurt elke keer als je op **A** drukt. Op je toetsenbord is dat de **spatiebalk**.

## Omhoog

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het A-blok. Klik op **x** en kies **vy (snelheid y)**.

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
    mySprite.vy = 0
})
```

**Weet je nog?** **vy** is de snelheid omhoog of omlaag.

## Een flinke sprong

Typ in dat blok **-250**. Vergeet het **min-streepje** niet!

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
    mySprite.vy = -250
})
```

**Waarom min?** Op het scherm is **omhoog** een **kleiner** getal. Bovenaan is y 0, weet je nog? Een snelheid **met een min** gaat dus **omhoog**. Daarna trekt de zwaartekracht je weer naar beneden.

## Probeer het

Druk op de **spatiebalk** (of op knop **A** van de spelcomputer). Spring op een plankje! 🦘

Druk nu een paar keer snel achter elkaar. Oei, je kunt **in de lucht** nog een keer springen. Zo vlieg je weg! Dat is niet eerlijk.

## 🧩 Nu: alleen springen vanaf de grond @showdialog

**Wat:** Je held mag alleen springen als hij **ergens op staat**.

**Waarom:** Anders kun je gewoon wegvliegen, en is er niks aan.

## Een vraag

Sleep ``||logic:als waar dan||`` uit ``||logic:Logisch||`` in het A-blok. Zet het **vy**-blok **in** het als-blok.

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
    if (true) {
        mySprite.vy = -250
    }
})
```

**Weet je nog?** Bij ``||logic:als||`` stelt de computer een vraag. Alleen bij **ja** doet hij wat erin staat.

## Sta je ergens op?

Klik op ``||scene:Scène||``. Sleep ``||scene:mySprite botst met muur links||`` op **waar**.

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
    if (mySprite.isHittingTile(CollisionDirection.Left)) {
        mySprite.vy = -250
    }
})
```

**Wat doet dit blokje?** Het kijkt of je sprite tegen een **muur** aan zit. Een baksteen is een muur.

## Onderaan

Klik in dat blokje op **links** en kies **onderaan**.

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

**Wat staat er nu?** _Als mySprite onderaan een muur raakt._ Dus: als je held **op** iets staat. Alleen dan mag hij springen!

## Probeer het

Druk weer snel achter elkaar op de spatiebalk. Spring je nu nog maar **één keer**? 🎉

Kijk ook naar het spook. Blijft hij soms **hangen** onder een plankje?

## 💡 Spoken gaan door muren @showdialog

Een spook kan natuurlijk **door muren** zweven. 👻 Maar in je spel stopt een muur **elke** sprite, ook het spook.

Dat kun je uitzetten, alleen voor het spook.

## Door muren zweven

Sleep ``||sprites:stel mySprite in op automatisch vernietigen UIT||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies bij het eerste pijltje **spook**.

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
spook.setFlag(SpriteFlag.AutoDestroy, false)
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

**Tip:** zoek je het blok niet? Typ **vernietigen** in het zoekvak.

## Beweeg door muren

Klik in dat blok op **automatisch vernietigen** en kies **beweeg door muren**. Klik op **UIT**, zodat er **AAN** staat.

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

**Wat staat er nu?** _Stel spook in op beweeg door muren AAN._ Nu zweeft het spook overal doorheen. Eng!

## Speel!

Klik op het **rondje met het pijltje** en speel. Spring over het spook, pak de munten op de plankjes en hou het vol! 🎮

## Klaar! @showdialog

Je hebt een **springspel** gemaakt, met **zwaartekracht**, een **tegelkaart** en **springen**! 🌟

🔑 **Geheime code: KANGOEROE**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Spring **hoger**: maak van **-250** het getal **-300**.
2. Zet de zwaartekracht op **100**. Hoe voelt het nu? Net als op de maan! 🌙
3. Open de tegelkaart en teken **meer plankjes**, zodat je overal kunt komen.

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
controller.moveSprite(mySprite, 150, 150)
mySprite.setStayInScreen(true)
scene.setBackgroundColor(7)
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
            "sprites.builtin.brick"
        ],
        "displayName": "speelveld"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
