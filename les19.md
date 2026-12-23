# Les 19: Sleutels en deuren

## Welkom! @showdialog

Dit is het **laatste deel** van je klimspel. 🏰

Er komt een **kasteel** met **deuren op slot**. Zoek de **sleutels**: met elke sleutel open je één deur. Achter de laatste deur wappert de **finishvlag**. Haal je die, dan heb je gewonnen! 🚩

## Je spel staat klaar

Je spel uit les 18 staat al in het werkveld. Speel het nog één keer. Kom je met de lift over het lavameer?

## Het kasteel

Klik op het kaartje in ``||scene:zet tegelkaart op||``. Klik op **Mijn materialen** en kies **kasteel**. Klik op **Klaar**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

Het kasteel lijkt op het level met de lift. Maar kijk goed: er staan **twee deuren** in, met een **slot**. 🔒

## Probeer het

Loop naar rechts. Kom je langs de **deur** onderaan de hoge muur? Nee! Een deur op slot is een **muur**.

## 🧩 Nu: sleutels @showdialog

**Wat:** Je maakt twee **sleutels** in het level.

**Waarom:** Met een sleutel maak je straks een deur open.

Een sleutel krijgt een **eigen type**: **Sleutel**. Net zoals je lift het type **Lift** heeft.

## Maak een sprite

Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

## Een doosje voor de sleutel

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **sleutel** en klik op **Ok**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

## Teken een sleutel

Klik op het **grijze vakje** en teken een **gele sleutel**. Klik op **Klaar**. 🔑

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

## Type Sleutel

Klik op het pijltje bij **Player** en kies **Nieuw type...** Typ **Sleutel** en klik op **Ok**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

## De eerste sleutel

Dupliceer ``||scene:plaats lift bovenop||`` en zet de kopie **onderaan** in ``||loops:bij opstarten||``. Kies **sleutel**. Typ kolom **7** en rij **6**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

Deze sleutel ligt **boven op** de hoge pilaar. Daar moet je naartoe klimmen!

## De tweede sleutel

Dupliceer het blok ``||variables:stel sleutel in op||`` en zet de kopie onderaan. Dupliceer ook het blok ``||scene:plaats sleutel bovenop||`` en zet die eronder. Typ bij de kopie kolom **23** en rij **5**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

**Hé, twee keer hetzelfde doosje?** Dat mag. Het doosje **sleutel** wijst nu naar de **tweede** sleutel. De eerste blijft gewoon in het level liggen.

## Probeer het

Zie je de **sleutel** boven op de pilaar? Klim ernaartoe. Er gebeurt nog niks als je hem raakt.

## 💡 Tellen met een variabele @showdialog

Een **variabele** is een doosje met een **getal** erin. 📦

Je maakt het doosje **sleutels**. Daarin tel je hoeveel sleutels je **op zak** hebt. Pak je een sleutel: **1 erbij**. Open je een deur: **1 eraf**.

## Je zakken zijn leeg

Klik op ``||variables:Variabelen||`` en klik op **Maak een variabele...** Typ **sleutels** en klik op **Ok**. Sleep ``||variables:stel sleutels in op 0||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
```

**Let op:** **sleutel** is één sleutel in het level. **sleutels** (met een s) is het getal: hoeveel je er hebt.

## Als je een sleutel raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een lege plek. Kies bij het tweede type **Sleutel**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
})
```

## Pak de sleutel

Sleep ``||sprites:vernietig mySprite||`` uit ``||sprites:Sprites||`` **in** het nieuwe blok. Sleep **otherSprite** uit het blok op **mySprite**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

**otherSprite** is de sleutel die je raakt. Die verdwijnt, want hij zit nu in je zak.

## Eén sleutel erbij

Sleep ``||variables:verander sleutels met 1||`` uit ``||variables:Variabelen||`` onder het vernietig-blok.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
```

## 🧩 Nu: de deur opendoen @showdialog

**Wat:** Loop je tegen een **deur**, dan gaat hij **open**.

**Waarom:** Een deur is een **muur**. Je spel moet dus kijken: tegen **welke** muur loop je aan? Is het een deur? Dan maak je er een open deur van, en is het geen muur meer.

## Als je tegen een muur loopt

Klik op ``||scene:Scène||``. Sleep ``||scene:op sprite van type Player botst tegen muur op location||`` naar een lege plek.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
})
```

**location** is de plek van de muur die je raakt.

## Een vraag

Sleep ``||logic:als waar dan||`` **in** het nieuwe blok.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (true) {
    }
})
```

## Is het een deur?

Sleep ``||scene:tegel op location is||`` uit ``||scene:Scène||`` op **waar**. Sleep **location** uit het botst-blok op de **location** in dit blokje. Klik op het vakje en kies de **deur met het slot**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
    }
})
```

**Wat staat er nu?** _Als de tegel waar je tegenaan loopt een deur op slot is._

## Een open deur

Sleep ``||scene:zet op location||`` **in** het als-blok. Sleep er weer **location** in. Klik op het vakje en kies de **open deur**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
    }
})
```

**Tip:** zie je de open deur niet bij **Mijn materialen**? Kijk dan bij **Gallerij**, bij de kerker (**Dungeon**).

## Geen muur meer

Sleep ``||scene:zet muur op location UIT||`` onder het vorige blok. Sleep er weer **location** in. Laat **UIT** staan.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
    }
})
```

**Waarom?** Een plaatje veranderen is niet genoeg. De tegel is nog steeds een **muur**. Nu zet je de muur **uit**, zodat je erdoor kunt.

## Eén sleutel eraf

Sleep ``||variables:verander sleutels met 1||`` onder het muur-blok. Typ **-1**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth)) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
```

## Probeer het

Loop tegen de **deur** onderaan de hoge muur. Gaat hij open? 🚪

Maar wacht... dat lukt ook **zonder** sleutel! Dat is niet de bedoeling.

## 💡 En @showdialog

Je kent ``||logic:of||`` al: **één** van de twee moet kloppen.

``||logic:en||`` is strenger: **allebei** moeten kloppen. 🔐

De deur gaat open als het een deur is **en** als je **meer dan 0** sleutels hebt.

## Deur en sleutel

Sleep ``||logic:en||`` uit ``||logic:Logisch||`` naar een lege plek. Zet het blok **tegel op location is** in het **linkergat**. Zet in het **rechtergat** ``||logic:0 = 0||``, en kies **>**. Zet het en-blok in het als-blok.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && 0 > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
```

## Heb je een sleutel?

Sleep ``||variables:sleutels||`` uit ``||variables:Variabelen||`` in het **linkergat** van het **>**-blok.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
```

**Wat staat er nu?** _Als de tegel een deur is **en** sleutels groter is dan 0._

## Probeer het

Loop zonder sleutel tegen de deur: hij blijft dicht. Klim nu op de **pilaar** en pak de sleutel. Gaat de deur nu open? 🔑🚪

## 🧩 Nu: de finishvlag @showdialog

**Wat:** Achter de **laatste deur** staat een **vlag**. Raak je die, dan heb je **gewonnen**!

**Waarom:** Nu heeft je spel een **einde**. Je wint door het hele level te halen.

## Maak een vlag

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een nieuwe variabele **vlag**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
let vlag = sprites.create(img`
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
```

## Teken de vlag

Teken een **vlag** in het grijze vakje. Kies bij het type **Nieuw type...** en typ **Vlag**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
    export const Vlag = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
let vlag = sprites.create(img`
    . . f f . . . . . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 2 2 2 2 f . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . f f f f f f . . . . . . . . .
    . f e e e e f . . . . . . . . .
    `, SpriteKind.Vlag)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
```

## Zet de vlag neer

Dupliceer een ``||scene:plaats sleutel bovenop||`` en zet de kopie onderaan. Kies **vlag**. Typ kolom **28** en rij **7**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
    export const Vlag = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
let vlag = sprites.create(img`
    . . f f . . . . . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 2 2 2 2 f . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . f f f f f f . . . . . . . . .
    . f e e e e f . . . . . . . . .
    `, SpriteKind.Vlag)
tiles.placeOnTile(vlag, tiles.getTileLocation(28, 7))
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
```

## Als je de vlag raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een lege plek. Kies bij het tweede type **Vlag**.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
    export const Vlag = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
let vlag = sprites.create(img`
    . . f f . . . . . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 2 2 2 2 f . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . f f f f f f . . . . . . . . .
    . f e e e e f . . . . . . . . .
    `, SpriteKind.Vlag)
tiles.placeOnTile(vlag, tiles.getTileLocation(28, 7))
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Vlag, function (sprite, otherSprite) {
})
```

## Gewonnen!

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **in** het vlag-blok.

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
    export const Vlag = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
let vlag = sprites.create(img`
    . . f f . . . . . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 2 2 2 2 f . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . f f f f f f . . . . . . . . .
    . f e e e e f . . . . . . . . .
    `, SpriteKind.Vlag)
tiles.placeOnTile(vlag, tiles.getTileLocation(28, 7))
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Vlag, function (sprite, otherSprite) {
    game.gameOver(true)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
namespace SpriteKind {
    export const Lift = SpriteKind.create()
    export const Sleutel = SpriteKind.create()
    export const Vlag = SpriteKind.create()
}
let sleutels = 0
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`kasteel`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
let sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(7, 6))
sleutel = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . f f f f . . . . . . . . . .
    . f 5 5 5 5 f . . . . . . . . .
    f 5 5 f f 5 5 f f f f f f f . .
    f 5 f . . f 5 5 5 5 5 5 5 5 f .
    f 5 5 f f 5 5 f f 5 f 5 f f . .
    . f 5 5 5 5 f . f . f . f . . .
    . . f f f f . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Sleutel)
tiles.placeOnTile(sleutel, tiles.getTileLocation(23, 5))
sleutels = 0
let vlag = sprites.create(img`
    . . f f . . . . . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 2 2 2 2 f . . .
    . . f 1 f 2 2 2 2 2 f f . . . .
    . . f 1 f 2 2 2 f f . . . . . .
    . . f 1 f 2 f f . . . . . . . .
    . . f 1 f f . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . . f 1 f . . . . . . . . . . .
    . f f f f f f . . . . . . . . .
    . f e e e e f . . . . . . . . .
    `, SpriteKind.Vlag)
tiles.placeOnTile(vlag, tiles.getTileLocation(28, 7))
game.setGameOverMessage(true, "Gewonnen!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Sleutel, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    sleutels += 1
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    if (tiles.tileAtLocationEquals(location, sprites.dungeon.doorLockedNorth) && sleutels > 0) {
        tiles.setTileAt(location, sprites.dungeon.doorOpenNorth)
        tiles.setWallAt(location, false)
        sleutels += -1
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Vlag, function (sprite, otherSprite) {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** en speel het hele kasteel. Klim, pak de sleutels, neem de lift en open de deuren. Haal jij de vlag? 🏆

**Tip:** springen = de **spatiebalk**. Op de lift: hou de spatiebalk **ingedrukt**.

## Klaar! @showdialog

Je klimspel is af! Je held **klimt**, neemt de **lift**, verzamelt **sleutels** en opent **deuren**. En je hebt ``||logic:en||`` geleerd. 🌟

🔑 **Geheime code: SLEUTELBOS**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat je held zeggen hoeveel sleutels hij heeft. Gebruik ``||sprites:mySprite zeg :)||`` met **sleutels** erin.
2. Teken een **derde deur** in het kasteel, en leg er een **derde sleutel** bij.
3. Speel een **geluidje** als een deur opengaat. Kijk bij ``||music:Muziek||``.

```template
namespace SpriteKind {
    export const Lift = SpriteKind.create()
}
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`liften`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let lift = sprites.create(img`
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    f 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 f
    f 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e 4 e e f
    f e e e e e e e e e e e e e e e e e e e e e e e e e e e e e e f
    f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f f
    . f f . . . . . . . . . . . . . . . . . . . . . . . . . . f f .
    `, SpriteKind.Lift)
tiles.placeOnTile(lift, tiles.getTileLocation(13, 14))
lift.vy = -30
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
game.onUpdate(function () {
    if (lift.y < 140) {
        lift.vy = 30
    }
    if (lift.y > 232) {
        lift.vy = -30
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Lift, function (sprite, otherSprite) {
    if (held.vy > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
        if (controller.A.isPressed()) {
            held.vy = -200
        }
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
    "toren": {
        "id": "toren",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxNDAwMTAwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAxMDEwMTAxMDAwMDAwMDAwMDAxMDEwMTAxMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMTAwMDAwMTAwMDAwMDAwMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDEwMTAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAxMDEwMDAwMDAwMDAwMDAwMTAwMDAwMDAwMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAxMDEwMDAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMTAwMDAwMTAwMDAwMDAwMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMzAzMDMwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEyMjIyMjIyMjIyMjIyMjIyMjIyMjAyMDAwMDAwMDAwMDAwMDAwMDIwMDIwMDAwMDAwMDAwMDAwMDAwMjAwMjIwMjIwMjAwMDAyMjIyMDAyMDAyMDAwMDAwMDAwMDAwMDAwMDIwMDIwMDAwMDAwMDIwMDAwMDAwMjAwMjAwMDAyMDAyMjAwMDAwMDAyMDAyMDAwMDAwMDAyMDAwMDAyMDIyMDIwMDAwMDAwMDIwMDAwMDAwMjAwMjIwMDIwMDAwMjAwMDAwMDAyMDAyMDAwMDAwMDAyMDAwMDAwMDIwMDIwMDAwMDAwMDIwMDAyMjAwMjAwMjAwMDAyMDAyMjAwMDAwMDAyMDAyMDAwMDAwMDAyMDAwMDAwMDIwMDIwMDAwMDAwMDIwMDAwMDAwMjAyMjIyMDIwMDIyMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorLockedNorth",
            "sprites.dungeon.hazardLava1"
        ],
        "displayName": "toren"
    },
    "liften": {
        "id": "liften",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxZTAwMTAwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDMwMzAxMDEwMTAxMDEwMTAzMDMwMzAzMDMwMzAzMDMwMTAxMDEwMTAxMDEwMTAxMDEwMTIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAyMjAyMDIyMDAyMDAwMDIwMjAwMDAwMDAwMDAwMDAwMDAwMDAyMDAyMDAwMDIwMjAwMDAwMDAyMjIyMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMDAwMDAwMDAwMDAwMjIyMjIyMjIyMjIyMjIwMDIyMjIyMjAwMDAwMDAwMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorLockedNorth",
            "sprites.dungeon.hazardLava1"
        ],
        "displayName": "liften"
    },
    "kasteel": {
        "id": "kasteel",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxZTAwMTAwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMTAxMDAwMTAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAyMDAwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAxMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDAwMDAwMDAwMDAwMDEwMDAyMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDMwMzAxMDEwMTAxMDEwMTAzMDMwMzAzMDMwMzAzMDMwMTAxMDEwMTAxMDEwMTAxMDEwMTIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjIyMjAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAwMDAwMDIyMDAyMDAwMDAwMjAwMDAwMDAwMDAwMDAyMjAyMDIyMDAyMDAwMDIwMjAwMDAwMDAwMDAwMDAwMDAwMjAyMDAyMDAwMDIwMjAwMDAwMDAyMjIyMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjAyMDAwMDIwMjAwMDAwMDAwMDAwMjIyMjIyMjIyMjIyMjIwMDIyMjIyMjAwMDAwMDAwMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorLockedNorth",
            "sprites.dungeon.hazardLava1"
        ],
        "displayName": "kasteel"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
