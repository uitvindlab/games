# Les 21: Rondjes en rondetijd

## Welkom! @showdialog

Je racespel uit les 20 krijgt nu **rondjes** en een **stopwatch**. ⏱️

Elke keer als je over de **finish** komt, telt je spel een rondje. Je ziet hoe lang je over dat rondje deed. En aan het eind zie je je **snelste ronde**.

Je hebt **60 seconden**. Hoeveel rondjes rij jij?

## Je spel staat klaar

Je racespel uit les 20 staat al in het werkveld. Rij nog één rondje. Zie je links de **witte streep** (de finish) en rechts de **grijze streep** (halverwege)?

## 💡 Waarom halverwege? @showdialog

Je wilt een rondje tellen als je over de **finish** rijdt. Maar wat als iemand **heen en weer** over de finish rijdt? Dan telt hij steeds een rondje erbij. Valsspelen! 🙅

Daarom ligt er **halverwege** de baan een **grijze streep**. Een rondje telt alleen als je **eerst** daar langs bent gekomen.

Of je daar al was, onthoud je in een variabele: **halverwege**. Die is **waar** of **onwaar**: ja of nee.

## Nog niet halverwege

Maak een variabele **halverwege**. Sleep ``||variables:stel halverwege in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Sleep ``||logic:onwaar||`` uit ``||logic:Logisch||`` op de **0**.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
```

Bij de start ben je nog **niet** halverwege geweest.

## Als je halverwege bent

Sleep ``||scene:op sprite van type Player overlapt op location||`` uit ``||scene:Scène||`` naar een lege plek. Klik op het vakje en kies de **grijze streep** van halverwege.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
})
```

## Onthoud het

Dupliceer ``||variables:stel halverwege in op onwaar||`` en zet de kopie **in** het nieuwe blok. Klik op **onwaar** en kies **waar**.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
```

## Als je over de finish rijdt

Sleep nog een ``||scene:op sprite van type Player overlapt op location||`` naar een lege plek. Kies de **witte finish**.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
})
```

## Een vraag

Sleep ``||logic:als waar dan||`` **in** het finish-blok.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (true) {
    }
})
```

## Was je halverwege?

Sleep ``||variables:halverwege||`` uit ``||variables:Variabelen||`` op **waar**.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
    }
})
```

**Wat staat er nu?** _Als je halverwege bent geweest._

## Opnieuw beginnen

Dupliceer ``||variables:stel halverwege in op onwaar||`` en zet de kopie **in** het als-blok.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
    }
})
```

**Waarom?** Voor het **volgende** rondje moet je weer opnieuw langs halverwege.

## Tel het rondje

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` **onderaan** in het als-blok.

```blocks
let halverwege = false
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
    }
})
```

Rechtsboven telt je **score** nu je rondjes. 🔢

## Probeer het

Rij een heel rondje. Krijg je **1 punt** als je over de finish komt? Rij nu eens heen en weer over de finish. Telt hij dan nog?

## 💡 Een stopwatch @showdialog

Je spel heeft een ingebouwde klok: ``||game:tijd sinds start (ms)||``. Die zegt hoeveel **milliseconden** het spel al draait. ⏱️

Hoe lang duurde je rondje? Dat is **de tijd nu** min **de tijd toen je rondje begon**. Die starttijd bewaar je in een variabele: **start**.

## Starttijd

Maak een variabele **start**. Sleep ``||variables:stel start in op 0||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
    }
})
```

Je eerste rondje begint als het spel begint: bij tijd **0**.

## De tijd nu

Maak een variabele **rondetijd**. Sleep ``||variables:stel rondetijd in op 0||`` **onderaan** in het als-blok van de finish. Sleep ``||game:tijd sinds start (ms)||`` uit ``||game:Spel||`` op de **0**.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = game.runtime()
    }
})
```

## Min de starttijd

Sleep ``||math:0 - 0||`` uit ``||math:Rekenen||`` op een lege plek. Zet ``||game:tijd sinds start (ms)||`` in het **linkergat** en ``||variables:start||`` in het **rechtergat**. Zet het min-blok in ``||variables:stel rondetijd in op||``.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = game.runtime() - start
    }
})
```

## In seconden

Sleep ``||math:0 ÷ 0||`` op een lege plek. Zet het **min-blok** in het **linkergat**. Typ rechts **1000**. Zet het deel-blok in ``||variables:stel rondetijd in op||``.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
    }
})
```

**Waarom ÷ 1000?** **1000 ms** is **1 seconde**. Zo krijg je je tijd in seconden, bijvoorbeeld **12.5**.

## Een nieuw rondje begint

Sleep ``||variables:stel start in op 0||`` **onderaan** in het als-blok. Zet er ``||game:tijd sinds start (ms)||`` in.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
    }
})
```

**Waarom?** Je volgende rondje begint **nu**. Dus de starttijd wordt de tijd van nu.

## Laat de tijd zien

Sleep ``||sprites:mySprite zeg :)||`` uit ``||sprites:Sprites||`` **onderaan** in het als-blok. Kies **auto**. Sleep ``||variables:rondetijd||`` op **:)**.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
    }
})
```

## Probeer het

Rij een rondje. Zegt je auto hoeveel **seconden** je erover deed? Rij er nog een. Ben je **sneller**? 🏎️

## 💡 De snelste ronde @showdialog

Je wilt je **beste tijd** onthouden. Daarvoor maak je nog een variabele: **besteTijd**.

Na elk rondje vraag je: is deze rondetijd **kleiner** dan de beste tijd? Dan heb je een **record**, en wordt dit je nieuwe beste tijd. 🏆

Je begint met een **heel groot** getal. Dan is je eerste rondje altijd een record.

## Een heel grote beste tijd

Maak een variabele **besteTijd**. Sleep ``||variables:stel besteTijd in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **999**.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
    }
})
```

## Is het een record?

Sleep ``||logic:als waar dan||`` **onderaan** in het als-blok van de finish. Zet er ``||logic:0 = 0||`` in en kies **<**. Zet ``||variables:rondetijd||`` in het **linkergat** en ``||variables:besteTijd||`` in het **rechtergat**.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
        }
    }
})
```

## Nieuw record!

Sleep ``||variables:stel besteTijd in op 0||`` **in** het nieuwe als-blok. Zet er ``||variables:rondetijd||`` in.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
            besteTijd = rondetijd
        }
    }
})
```

**Wat staat er nu?** _Als de rondetijd kleiner is dan de beste tijd, dan wordt de rondetijd de nieuwe beste tijd._

## 🧩 Nu: race tegen de klok @showdialog

**Wat:** Je hebt **60 seconden**. Daarna zie je je **snelste ronde**, en het spel is afgelopen.

**Waarom:** Zo heeft je race een **einde**. En je kunt steeds proberen om meer rondjes te rijden.

## 60 seconden

Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **60**.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
info.startCountdown(60)
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
            besteTijd = rondetijd
        }
    }
})
```

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` naar een lege plek.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
info.startCountdown(60)
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
            besteTijd = rondetijd
        }
    }
})
info.onCountdownEnd(function () {
})
```

## Je snelste ronde

Sleep ``||game:splash||`` uit ``||game:Spel||`` **in** het nieuwe blok. Typ **Snelste ronde**. Klik op het **plusje** en sleep ``||variables:besteTijd||`` in het nieuwe gat.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
info.startCountdown(60)
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
            besteTijd = rondetijd
        }
    }
})
info.onCountdownEnd(function () {
    game.splash("Snelste ronde", besteTijd)
})
```

**splash** laat een groot bericht zien. Pas als je op **A** drukt, gaat het spel verder.

## Einde van de race

Sleep ``||game:game over WIN||`` **onder** het splash-blok.

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
info.startCountdown(60)
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
            besteTijd = rondetijd
        }
    }
})
info.onCountdownEnd(function () {
    game.splash("Snelste ronde", besteTijd)
    game.gameOver(true)
})
```

Je **score** is het aantal rondjes dat je reed.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
let halverwege = false
let start = 0
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
halverwege = false
start = 0
let besteTijd = 999
info.startCountdown(60)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorDark2, function (sprite, location) {
    halverwege = true
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.floorLight2, function (sprite, location) {
    if (halverwege) {
        halverwege = false
        info.changeScoreBy(1)
        let rondetijd = (game.runtime() - start) / 1000
        start = game.runtime()
        auto.sayText(rondetijd)
        if (rondetijd < besteTijd) {
            besteTijd = rondetijd
        }
    }
})
info.onCountdownEnd(function () {
    game.splash("Snelste ronde", besteTijd)
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Race!

Klik op het **rondje met het pijltje** en race 60 seconden. Hoeveel rondjes rij jij? En wat is je **snelste ronde**? 🏁

## Klaar! @showdialog

Je race heeft nu **rondjes**, een **stopwatch**, een **record** en een **klok**. Je hebt gerekend met **tijd** en met **waar en onwaar**. 🌟

🔑 **Geheime code: STOPWATCH**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat je auto **Record!** zeggen als je een nieuwe beste tijd rijdt.
2. Geef de speler **5 seconden extra** bij elk rondje. Zoek ``||info:verander aftellen met (s)||``.
3. Maak de race **spannender**: zet het aftellen op **45** seconden.

```template
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
```

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "circuit": {
        "id": "circuit",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxNjAwMGYwMDAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDMwMzA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwMzAzMDQwNDAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDQwNDAzMDMwNDA0MDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzA0MDQwNDA0MDQwNDAzMDMwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDQwNDA0MDQwNDA0MDMwMzAzMDMwMzAzMDQwNDAzMDMwMjAyMDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzAzMDMwMTAxMDMwMzA0MDQwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDQwNDAzMDMwNDA0MDMwMzAzMDMwMzAzMDQwNDAzMDMwNDA0MDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDMwMzA0MDQwMzAzMDQwNDA0MDQwNDA0MDQwNDAzMDMwNDA0MDQwNDA0MDQwNDA0MDQwNDAzMDMwNDA0MDQwNDA0MDQwNDA0MDMwMzA0MDQwNDA0MDQwNDA0MDQwNDA0MDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzIyMjIyMjIyMjIyMjIyMjIyMjIyMjIwMjAwMDAwMDAwMDAwMDAwMDAwMDIwMDIwMDAwMDAwMDAwMDAwMDAwMDAyMDAyMjAyMjIyMjIyMjIyMjIyMjAyMjAwMjIwMjIyMjIyMjIyMjIyMjIwMjIwMDIyMDIyMDIwMDAwMjAyMjIyMDIyMDAyMjAyMjAyMDAwMDIwMjIyMjAyMjAwMjIwMjIwMjIwMDIyMDIyMjIwMjIwMDIyMDIyMDIyMDAyMjAyMjIyMDIyMDAyMjAyMjAyMjAwMjIwMjIyMjAyMjAwMjIwMjIwMjIwMDIyMDIyMjIwMjIwMDIyMDIyMDIyMDAyMjAyMjIyMDIyMDAyMDAwMDAwMjAwMjAwMDAwMDAwMjAwMjAwMDAwMDIwMDIwMDAwMDAwMDIwMjIyMjIyMjIyMjIyMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.dungeon.floorDark2",
            "sprites.dungeon.floorLight2",
            "sprites.castle.tileGrass1",
            "sprites.dungeon.darkGroundCenter"
        ],
        "displayName": "circuit"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
