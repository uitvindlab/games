# Les 10: De eindbaas

## Welkom! @showdialog

Dit is de **laatste les** van je eerste spel. En elk goed spel eindigt met... een **eindbaas**! 👾

Kom je in level 2, dan wacht daar een groot monster dat door het level **stuitert**. Raak hem **5 keer** met je vuurbal om te winnen. Maar wees snel: de klok tikt!

## Je spel staat klaar

Je spel uit les 9 staat al in het werkveld. Speel het nog één keer en kijk goed naar **level 2**. Daar komt de baas!

## 💡 Wat is een eindbaas? @showdialog

Een **eindbaas** is de sterkste vijand van het spel. Hij komt aan het **eind**, en je moet hem verslaan om te winnen. 💪

Een baas is groter dan gewone vijanden, en hij kan **meer hebben**: hij gaat pas weg als je hem een paar keer raakt.

## Maak de baas

Sleep ``||sprites:stel mySprite2 in op maak soort sprite||`` **onderaan** in het kist-blok (``||scene:op sprite van type Player overlapt schatkist op location||``). Klik op **mySprite2**, kies **Nieuwe variabele...** en noem hem **baas**.

```blocks
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

**Waarom in het kist-blok?** De baas moet pas komen als je naar **level 2** gaat. En dat gebeurt als je de kist raakt.

## Teken de baas

Klik op het **grijze vakje** en teken een groot, eng monster. Gebruik het **hele** vakje! Klik op **Klaar**.

```blocks
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Player)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

**Tip:** een baas mag er gemeen uitzien: hoorns, tanden, boze ogen. 😈

## 💡 Een nieuwe soort @showdialog

Weet je nog wat een **soort** is? Player, Food, Enemy... 🏷️

De baas is geen gewone vijand. Als je hem raakt, moet er **iets anders** gebeuren dan bij het spook. Daarom maak je een **nieuwe soort**: **Baas**.

## Soort Baas

Klik op **Player** in het baas-blok en kies **Voeg een nieuwe kind toe...** (kind is Engels voor soort). Typ **Baas** en bevestig.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

Nu heeft je spel vijf soorten: Player, Food, Enemy, Projectile en **Baas**.

## Achterin het level

Sleep ``||sprites:verplaats mySprite naar x 0 y 0||`` onder het baas-blok. Kies **baas**, en typ **400** bij x en **40** bij y.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

**Waarom 400?** Level 2 is **480** breed. Bij 400 zit de baas bijna aan het **eind**, ver van jou.

## Laat hem bewegen

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` eronder. Kies **baas**, typ **60** bij vx en **40** bij vy.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

Nu vliegt de baas schuin weg. Maar hij vliegt zo het level uit!

## Stuiteren

Sleep ``||sprites:stel mySprite in op botsen tegen muur AAN||`` eronder. Kies **baas**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

**Wat doet dit blok?** Raakt de baas een muur of de rand, dan **stuitert** hij terug, net als een bal. 🏀

## Probeer het

Haal de schatkist. Zie je de baas door level 2 stuiteren? Raak hem eens met een vuurbal. Er gebeurt nog niks!

## 🧩 Nu: de baas raken @showdialog

**Wat:** De baas heeft **5 levens**. Elke vuurbal die hem raakt, kost hem er **één**. Boven zijn hoofd zie je hoeveel hij er nog heeft.

**Waarom:** Zo moet je hem een paar keer raken. Dat is spannender dan één schot!

## Levens van de baas

Maak bij ``||variables:Variabelen||`` een nieuwe variabele: **baasLeven**. Sleep ``||variables:stel baasLeven in op 0||`` **onderaan** in het kist-blok. Typ **5**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

**Waarom een variabele?** Het ``||info:leven||``-blok is voor **jouw** levens. De baas krijgt zijn eigen doosje.

## Laat het zien

Sleep ``||sprites:mySprite zeg :)||`` eronder. Kies **baas**. Sleep het ronde blokje ``||variables:baasLeven||`` op de **:)**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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

Nu staat er een **5** boven de baas.

## Als je de baas raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een lege plek. Kies **Projectile** en **Baas**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
})
```

## Weg met de vuurbal

Sleep ``||sprites:vernietig mySprite||`` erin. Sleep het rode **sprite** uit de bovenkant van het blok op **mySprite**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
})
```

**Weet je nog?** **sprite** is hier de vuurbal.

## Eentje minder

Sleep ``||variables:verander baasLeven met 1||`` eronder. Typ **-1**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
})
```

## Laat het opnieuw zien

Sleep nog een ``||sprites:baas zeg baasLeven||`` eronder. Dupliceren mag!

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
})
```

Anders blijft er steeds **5** staan, ook als hij er minder heeft.

## 🧩 Nu: verslagen! @showdialog

**Wat:** Heeft de baas **0** levens, dan gaat hij in **vlammen** op en heb **jij** gewonnen!

**Waarom:** De baas verslaan is nu het **doel** van je spel. De deur doet niet meer mee.

## Op nul?

Sleep ``||logic:als waar dan||`` onderaan in het raak-blok. Sleep ``||logic:0 = 0||`` uit ``||logic:Logisch||`` op **waar**. Sleep ``||variables:baasLeven||`` op de **linker 0**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
    }
})
```

**Wat staat er nu?** _Als baasLeven = 0 dan..._ De computer kijkt dus na elk schot of de baas op is.

## In vlammen op

Sleep ``||sprites:vernietig mySprite||`` **in** het als-blok. Kies **baas**. Klik op het **plusje** en kies het effect **vuur**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
    }
})
```

🔥 Bij het plusje kun je ook een ander effect kiezen. Probeer ze maar!

## Het winnende blok

Zoek het deur-blok (``||scene:op sprite van type Player overlapt deur op location||``). Sleep het blok ``||game:game over WIN||`` daaruit, en zet het **onder** het vernietig-blok in het als-blok.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.doorOpenNorth, function (sprite, location) {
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Nu win je door de **baas** te verslaan, en niet meer door de deur.

## Weg met de deur

Het deur-blok is nu leeg. Sleep het naar de **Gereedschapskist** om het weg te gooien.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

## Pas op voor de baas

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een lege plek. Kies bij de tweede **Baas**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Baas, function (sprite, otherSprite) {
})
```

## Au!

Sleep ``||info:verander leven met -1||`` erin.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Baas, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
})
```

## Terug naar het begin

Sleep ``||sprites:verplaats mySprite naar x 0 y 0||`` eronder. Typ **20** bij x en **90** bij y.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Baas, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    mySprite.setPosition(20, 90)
})
```

**Waarom?** Anders blijf je de baas raken en ben je in één keer al je levens kwijt.

## 🧩 Nu: de klok is je vijand @showdialog

**Wat:** Je krijgt **60** seconden. Is de tijd op voordat de baas verslagen is? Dan heb je **verloren**.

**Waarom:** Nu win je alleen door de baas te verslaan. Dat maakt het spel **spannend** tot het eind!

## Meer tijd

Typ in het blok ``||info:start aftellen 30 (s)||`` het getal **60**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
info.startCountdown(60)
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Baas, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    mySprite.setPosition(20, 90)
})
```

## Tijd op = verloren

Klik in het blok ``||info:op einde van het aftellen||`` op **WIN**, zodat er **VERLIES** staat.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let baas: Sprite = null
let baasLeven: number = null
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
info.startCountdown(60)
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setCurrentTilemap(tilemap`level2`)
    mySprite.setPosition(20, 90)
    tiles.placeOnRandomTile(munt, sprites.castle.shrub)
    baas = sprites.create(img`
        . . f f . . . . . . . . f f . .
        . f 5 f . . . . . . . . f 5 f .
        . f 5 5 f f f f f f f f 5 5 f .
        . . f a a a a a a a a a a f . .
        . f a a a a a a a a a a a a f .
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a 1 f 1 a a a a 1 f 1 a a f
        f a a 1 1 1 a a a a 1 1 1 a a f
        f a a a a a a a a a a a a a a f
        f a a f f f f f f f f f f a a f
        f a a f 1 f 1 f f 1 f 1 f a a f
        f a a f f f f f f f f f f a a f
        . f a a a a a a a a a a a a f .
        . f a a f f a a a a f f a a f .
        . f a a f . f a a f . f a a f .
        . . f f . . . f f . . . f f . .
        `, SpriteKind.Baas)
    baas.setPosition(400, 40)
    baas.setVelocity(60, 40)
    baas.setBounceOnWall(true)
    baasLeven = 5
    baas.sayText(baasLeven)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    baas.sayText(baasLeven)
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Baas, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    mySprite.setPosition(20, 90)
})
```

## Speel!

Klik op het **rondje met het pijltje** en speel je **hele** spel. Munten, spook, springen, schatkist, en dan... de **baas**! 👾🔥

## Klaar! @showdialog

🎉 **Je eerste spel is af!** Met een held die loopt en springt, munten, een spook, levels, vuurballen, geluid en een **eindbaas**. Dat is een echt spel!

🔑 **Geheime code: EINDBAAS**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Geef de baas **10** levens. Kun je hem nog verslaan?
2. Laat de baas **sneller** worden als hij geraakt wordt, met ``||sprites:stel snelheid baas in op||``.
3. Laat iemand anders je spel spelen. Wat vinden ze ervan? Wat zou jij nog veranderen?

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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(info.highScore(), 2000, false)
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
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
    mySprite.setPosition(80, 60)
    spook.setPosition(400, 0)
    music.play(music.melodyPlayable(music.powerDown), music.PlaybackMode.InBackground)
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
        music.play(music.melodyPlayable(music.jumpUp), music.PlaybackMode.InBackground)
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
    music.play(music.melodyPlayable(music.pewPew), music.PlaybackMode.InBackground)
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
