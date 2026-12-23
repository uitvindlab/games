# Les 9: Geluid en een eigen einde

## Welkom! @showdialog

Je spel ziet er goed uit. Maar het is nog **heel stil**! 🤫

Vandaag krijgt je spel **geluid**: bij munten, springen, schieten en als het spook je pakt. En je maakt je eigen **einde**: een feestje als je wint, en je held vertelt aan het begin wat je **beste score** is. 🏆

## Je spel staat klaar

Je spel uit les 8 staat al in het werkveld. Zet het geluid van je computer **aan**. 🔊

## 💡 Geluid in je spel @showdialog

In echte spellen hoor je bijna altijd iets als er wat gebeurt: **pling** bij een munt, **boing** bij een sprong. Daardoor **voel** je wat er gebeurt, ook als je niet goed kijkt. 🎵

De blokken bij ``||music:Muziek||`` zijn in het **Engels**. **play sound** betekent: speel geluid. **in background** betekent: op de achtergrond, dus het spel gaat gewoon door.

## Pling!

Klik op ``||music:Muziek||``. Sleep ``||music:play sound ba ding in background||`` **onderaan** in het munt-blok (``||sprites:op sprite overlapt met otherSprite van type Food||``).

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

**Tip:** klik op het pijltje bij het geluid. Dan hoor je alle geluiden en kun je een andere kiezen.

## Probeer het

Pak een munt. Hoor je **pling**? 🪙

## Boing!

Sleep nog een ``||music:play sound in background||`` in het A-blok, **onder** ``||sprites:stel mySprite vy (snelheid y) in op -250||``. Kies het geluid **spring omhoog**.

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

**Let op:** zet het echt **in** het als-blok. Anders hoor je ook een sprong als je in de lucht op A drukt.

## Pew pew!

Sleep nog een ``||music:play sound in background||`` **onderaan** in het blok ``||controller:op B knop ingedrukt||``. Kies **pew pew**.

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

## Au!

Sleep nog een ``||music:play sound in background||`` **onderaan** in het spook-blok (``||sprites:op sprite overlapt met otherSprite van type Enemy||``). Kies **afsluiten**.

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

## Probeer het

Speel en luister. Hoor je alle vier de geluiden? Munt, springen, schieten en het spook. 🔊

## 🧩 Nu: je eigen einde @showdialog

**Wat:** Je kiest je **eigen tekst** voor het einde. En als je wint, regent het **confetti**!

**Waarom:** Je spel is nu bijna af. Een eigen einde maakt het echt **jouw** spel.

## Kies je eigen tekst

Zoek in ``||loops:bij opstarten||`` het blok ``||game:gebruik bericht Gewonnen! voor WIN||``. Klik op **Gewonnen!** en typ je eigen tekst, bijvoorbeeld **Hoera, gewonnen!**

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
game.setGameOverMessage(true, "Hoera, gewonnen!")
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

**Tip:** hou het **kort**, anders past het niet op het scherm.

## En als je verliest

Doe hetzelfde in het blok ``||game:gebruik bericht Helaas! voor VERLIES||``. Typ bijvoorbeeld **Volgende keer beter!**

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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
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

## Confetti!

Sleep ``||game:gebruik effect confetti voor WIN||`` eronder.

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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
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

🎉 Klik op **confetti** om de andere effecten te zien. Kies je favoriet!

## Probeer het

Speel tot je wint (of tot de klok op 0 staat). Zie je je eigen tekst en confetti? 🎊

## 💡 Wat is een topscore? @showdialog

Je spel onthoudt je **beste score** ooit, ook als je opnieuw begint. Dat heet de **topscore**. 🏅

Haal je een nieuwe topscore, dan zie je aan het eind **New Best Score!** Dat is Engels voor: nieuwe beste score.

Laat je held aan het begin vertellen wat de topscore is. Dan weet je wat je moet verslaan!

## Je held praat

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:mySprite zeg :)||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het **plusje** in het blok.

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
game.setGameOverMessage(true, "Hoera, gewonnen!")
game.setGameOverMessage(false, "Volgende keer beter!")
game.setGameOverEffect(true, effects.confetti)
mySprite.sayText(":)", 2000, false)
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

Bij het plusje kun je kiezen hoe lang hij het zegt: **2000 ms** is 2 seconden.

## Zeg de topscore

Klik op ``||info:Info||``. Sleep het ronde blokje ``||info:topscore||`` op de **:)**.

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

Speel je voor het eerst, dan is de topscore nog **0**. Speel een paar keer en kijk of hij hoger wordt!

## Speel!

Klik op het **rondje met het pijltje** en speel. Kun je je eigen topscore verslaan? 🏆

## Klaar! @showdialog

Je spel heeft nu **geluid**, een eigen **einde** en een **topscore**! 🌟

🔑 **Geheime code: TOETERTJE**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Kies voor elk moment een **ander** geluid. Welke past het best?
2. Geef **VERLIES** ook een effect, met ``||game:gebruik effect||``.
3. Laat ook het **spook** iets zeggen aan het begin, zoals **Boe!**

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
