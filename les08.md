# Les 8: Je held loopt echt

## Welkom! @showdialog

Je held glijdt nu over het scherm, net als een stoel op wieltjes. 🪑 Vandaag gaat hij echt **lopen**: met zijn **benen**!

Je tekent hem van **opzij**, in twee plaatjes. Die wisselen elkaar heel snel af. En als bonus schiet je vuurbal voortaan de kant op waar je held **kijkt**. 🔥

## Je spel staat klaar

Je spel uit les 7 staat al in het werkveld. Loop even heen en weer. Bewegen de benen van je held? Nog niet! 🦵

## 💡 Wat is een animatie? @showdialog

Heb je wel eens een **flipboekje** gemaakt? Op elke bladzijde teken je een plaatje dat net een beetje anders is. Blader je snel, dan lijkt het of het **beweegt**. 📖

Een **animatie** in je spel werkt precies zo. Twee plaatjes van je held, eentje met de benen **uit elkaar** en eentje met de benen **naast elkaar**. Wissel ze snel af, en hij **loopt**!

## Als je naar rechts gaat

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek**. Klik op **A** en kies **rechts**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

**Wat doet dit blok?** Wat erin staat, gebeurt **één keer** op het moment dat je op het pijltje naar **rechts** drukt.

## Animeer!

Klik op ``||animation:Animatie||``. Sleep ``||animation:animeer mySprite frames interval (ms) 500 lus UIT||`` **in** het rechts-blok.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 500, false)
})
```

**Frames** zijn de bladzijden van je flipboekje.

## Teken twee plaatjes

Klik op het **vakje** achter **frames**. Teken je held van **opzij**, met zijn neus naar **rechts** en de benen **uit elkaar**. Rechts zie je je plaatjes onder elkaar. Klik onder je eerste plaatje op het knopje **Huidige frame dupliceren** (twee velletjes). Verander in de kopie de **benen**: zet ze **naast elkaar**. Klik op **Klaar**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 500, false)
})
```

**Tip:** met het **plusje** rechts maak je een nieuw, leeg plaatje. Maar dupliceren is handiger: dan hoef je alleen de **benen** opnieuw te tekenen.

## Snel wisselen

Typ bij **interval (ms)** het getal **150**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, false)
})
```

**Wat is 150 ms?** Iets meer dan een **tiende seconde**. Zo vaak wisselt het plaatje. Hoe kleiner het getal, hoe sneller je held trappelt.

## Steeds opnieuw

Klik op **UIT** achter **lus**, zodat er **AAN** staat.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
```

**Wat is een lus?** Dan begint de animatie na het laatste plaatje **opnieuw** bij het eerste. Zo blijft hij lopen.

## Probeer het

Loop naar **rechts**. Bewegen de benen? 🚶

Laat het pijltje los. Hé, hij blijft **trappelen**, ook als hij stilstaat! Dat lossen we op.

## Als je loslaat

Sleep nog een ``||controller:op A knop ingedrukt||`` naar een lege plek. Kies **rechts** en klik op **ingedrukt**: kies **losgelaten**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
})
```

**Wat doet dit blok?** Wat erin staat, gebeurt als je het pijltje **loslaat**.

## Stop de animatie

Sleep ``||animation:stop alle animaties op mySprite||`` uit ``||animation:Animatie||`` **in** het losgelaten-blok.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
```

Nu stopt het flipboekje als je loslaat. Je held blijft staan zoals hij was.

## Nu naar links

Klik met de rechtermuisknop op het blok ``||controller:op rechts knop ingedrukt||`` en kies **Dupliceren**. Kies in de kopie **links**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
```

**Tip:** het blok wordt **grijs**? Dat komt omdat er nu twee dezelfde blokken zijn. Zodra je **links** kiest, is het weer goed.

## Spiegel je plaatjes

Klik op de frames in het **links**-blok. Klik rechts op het eerste plaatje, en dan bovenaan op de knop **Horizontaal omdraaien**. Doe hetzelfde met het tweede plaatje. Klik op **Klaar**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . f 9 9 f 9 9 f . . . .
        . . . . f 9 9 f . f 9 9 f . . .
        . . . f e e f . . . f e e f . .
        . . . . f f . . . . . f f . . .
        `, img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
```

**Welke knop is het?** Hou je muis stil boven een knop, dan zie je zijn naam. Nu kijkt je held naar **links** als hij naar links loopt. 🪞

## Ook links loslaten

Dupliceer het blok ``||controller:op rechts knop losgelaten||`` en kies **links**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . f 9 9 f 9 9 f . . . .
        . . . . f 9 9 f . f 9 9 f . . .
        . . . f e e f . . . f e e f . .
        . . . . f f . . . . . f f . . .
        `, img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.left.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
```

## Probeer het

Loop heen en weer. Loopt je held echt, naar **allebei** de kanten? Stopt hij als je loslaat? 🎉

## 🧩 Nu: schieten waar je kijkt @showdialog

**Wat:** Je vuurbal gaat de kant op waar je held **kijkt**.

**Waarom:** Het spook komt vaak van **links**. Nu kun je hem eindelijk raken!

Je onthoudt de richting in een **variabele**: **200** is naar rechts, **-200** naar links.

## Een doosje voor de richting

Maak bij ``||variables:Variabelen||`` een nieuwe variabele: **richting**. Sleep ``||variables:stel richting in op 0||`` in ``||loops:bij opstarten||``, onder ``||variables:stel spookSnelheid in op 40||``. Typ **200**.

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
let richting = 200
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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . f 9 9 f 9 9 f . . . .
        . . . . f 9 9 f . f 9 9 f . . .
        . . . f e e f . . . f e e f . .
        . . . . f f . . . . . f f . . .
        `, img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.left.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
```

Aan het begin van het spel kijkt je held naar **rechts**.

## Rechts is 200

Sleep nog een ``||variables:stel richting in op||`` **bovenaan** in het blok ``||controller:op rechts knop ingedrukt||``. Typ **200**.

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
let richting = 200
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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    richting = 200
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    animation.runImageAnimation(mySprite, [img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . f 9 9 f 9 9 f . . . .
        . . . . f 9 9 f . f 9 9 f . . .
        . . . f e e f . . . f e e f . .
        . . . . f f . . . . . f f . . .
        `, img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.left.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
```

## Links is -200

Sleep nog een ``||variables:stel richting in op||`` **bovenaan** in het blok ``||controller:op links knop ingedrukt||``. Typ **-200**.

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
let richting = 200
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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    richting = 200
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    richting = -200
    animation.runImageAnimation(mySprite, [img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . f 9 9 f 9 9 f . . . .
        . . . . f 9 9 f . f 9 9 f . . .
        . . . f e e f . . . f e e f . .
        . . . . f f . . . . . f f . . .
        `, img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.left.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
```

**Weet je nog?** Een **min** betekent: de andere kant op.

## Schiet die kant op

Zoek het blok ``||controller:op B knop ingedrukt||``. Sleep het ronde blokje ``||variables:richting||`` op de **200** achter **vx**.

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
let richting = 200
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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, richting, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    richting = 200
    animation.runImageAnimation(mySprite, [img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . f 9 9 f 9 9 f . . . . .
        . . . f 9 9 f . f 9 9 f . . . .
        . . f e e f . . . f e e f . . .
        . . . f f . . . . . f f . . . .
        `, img`
        . . . . . f f f f f . . . . . .
        . . . . f 4 4 4 4 4 f . . . . .
        . . . f 4 4 4 4 4 4 4 f . . . .
        . . . f 4 4 d d d d d f . . . .
        . . . f 4 d d d f d d f . . . .
        . . . f d d d d d d d f . . . .
        . . . f d d d d d 2 2 f . . . .
        . . . . f d d d d d f . . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . f 8 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 d f 8 8 f . . . .
        . . . . f 8 8 8 8 8 f . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f 9 9 9 f . . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.right.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    richting = -200
    animation.runImageAnimation(mySprite, [img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . f 9 9 f 9 9 f . . . .
        . . . . f 9 9 f . f 9 9 f . . .
        . . . f e e f . . . f e e f . .
        . . . . f f . . . . . f f . . .
        `, img`
        . . . . . . f f f f f . . . . .
        . . . . . f 4 4 4 4 4 f . . . .
        . . . . f 4 4 4 4 4 4 4 f . . .
        . . . . f d d d d d 4 4 f . . .
        . . . . f d d f d d d 4 f . . .
        . . . . f d d d d d d d f . . .
        . . . . f 2 2 d d d d d f . . .
        . . . . . f d d d d d f . . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . f 8 8 8 8 8 8 8 f . . .
        . . . . f 8 8 f d 8 8 8 f . . .
        . . . . . f 8 8 8 8 8 f . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . . f 9 9 9 f . . . . .
        . . . . . f e e e e f . . . . .
        . . . . . . f f f f . . . . . .
        `], 150, true)
})
controller.left.onEvent(ControllerButtonEvent.Released, function () {
    animation.stopAnimation(animation.AnimationTypes.All, mySprite)
})
```

**Wat staat er nu?** De vuurbal vliegt met snelheid **richting**. Dat is 200 of -200, net hoe je held kijkt.

## Speel!

Klik op het **rondje met het pijltje** en speel. Loop, spring en schiet naar **twee kanten**! 🎮

## Klaar! @showdialog

Je held **loopt** nu echt, met een **animatie**, en schiet de kant op waar hij kijkt! 🌟

🔑 **Geheime code: FLIPBOEK**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Teken een **derde** plaatje in je animatie, met de armen anders.
2. Geef het **spook** ook een animatie: laat hem **zweven** met twee plaatjes, een beetje hoger en een beetje lager. Zet het blok in ``||loops:bij opstarten||``.
3. Maak de vuurbal sneller: **300** en **-300**.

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
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . 4 4 . .
        . 4 5 5 4 .
        4 5 1 5 5 4
        4 5 5 5 5 4
        . 4 5 5 4 .
        . . 4 4 . .
        `, mySprite, 200, 0)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(5)
    spook.setPosition(mySprite.x + 150, 0)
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
