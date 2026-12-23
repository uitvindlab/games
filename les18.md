# Les 18: Bewegende liften

## Welkom! @showdialog

Je klimspel uit les 17 krijgt een **nieuw level** met een groot **lavameer**. 🌋

Daar kom je niet overheen met springen. Daarom bouw je een **lift**: een plank die vanzelf **op en neer** gaat. Spring erop, en laat je naar boven brengen!

## Je spel staat klaar

Je spel uit les 17 staat al in het werkveld. Speel het nog één keer. Klim je nog tegen de muren op?

## 🧩 Nu: een nieuw level @showdialog

**Wat:** Je kiest de tegelkaart **liften**.

**Waarom:** In dit level ligt een lavameer. Aan de overkant, hoog boven de lava, gaat het level verder.

## Het lavameer

Klik op het kaartje in ``||scene:zet tegelkaart op||``. Klik op **Mijn materialen** en kies **liften**. Klik op **Klaar**.

```blocks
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

Je held begint nog steeds linksonder, want het level begint op dezelfde plek.

## Probeer het

Loop naar **rechts** en klim over de muren. Zie je het **lavameer**? Probeer er maar overheen te springen... Het is te breed! 🔥

## 💡 Een nieuw soort sprite @showdialog

Elke sprite heeft een **type**. Je held is een **Player**. Munten waren **Food**, het spook was **Enemy**.

Een lift is geen speler, geen eten en geen vijand. Daarom maak je een **eigen type**: **Lift**. 🛗

Zo kan je spel straks zien: _je held raakt een lift_.

## Maak een sprite

Sleep ``||variables:stel mySprite in op maak soort sprite||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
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
```

## Een doosje voor de lift

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **lift** en klik op **Ok**.

```blocks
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
```

## Teken een lift

Klik op het **grijze vakje** en teken een **lange, platte plank**. Maak het plaatje **breder** met de getallen linksonder in de tekenaar: typ **32** bij de breedte. Klik op **Klaar**.

```blocks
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
```

**Tip:** teken de **bovenste rij** helemaal vol. Daar staat je held straks op.

## Type Lift

Klik in het lift-blok op het pijltje bij **Player** en kies **Nieuw type...** Typ **Lift** en klik op **Ok**.

```blocks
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

Nu is de lift geen speler meer, maar een **Lift**.

## Waar staat de lift?

Klik met de **rechtermuisknop** op ``||scene:plaats held bovenop||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Kies **lift**. Typ bij kolom **13** en bij rij **14**.

```blocks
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

Nu hangt de lift boven het lavameer.

## Probeer het

Loop naar het lavameer. Zie je de lift? Spring er eens op... Je valt er **dwars doorheen**! Een sprite is geen muur. Daar gaan we wat aan doen. 😮

## 🧩 Nu: de lift beweegt @showdialog

**Wat:** Je geeft de lift een **snelheid** omhoog.

**Waarom:** Een lift die stilstaat, brengt je nergens heen. Weet je nog? **vy** is de snelheid omhoog en omlaag. Omhoog is **min**.

## Omhoog

Sleep ``||sprites:stel mySprite x in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Kies **lift** en **vy (snelheid y)**. Typ **-30**.

```blocks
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
```

**Waarom maar 30?** Een lift gaat rustig. Je held moet er nog op kunnen springen!

## Probeer het

Kijk naar de lift. Hij gaat omhoog... en omhoog... en hij **stopt nooit**. Daag, lift! 👋

## 💡 Te hoog? Te laag? @showdialog

Een echte lift **keert om** als hij boven is, en ook als hij beneden is. 🛗

Je spel kijkt daarom steeds naar de **y** van de lift. Weet je nog? Hoe **kleiner** y, hoe **hoger** op het scherm.

• Is y **kleiner dan 140**? Dan is hij boven: ga **omlaag** (30).
• Is y **groter dan 232**? Dan is hij beneden: ga **omhoog** (-30).

## Steeds opnieuw kijken

Sleep ``||game:bij spel update||`` uit ``||game:Spel||`` naar een **lege plek**.

```blocks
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
})
```

Wat hierin staat, doet je spel **steeds opnieuw**, heel snel achter elkaar.

## Een vraag

Sleep ``||logic:als waar dan||`` **in** het blok ``||game:bij spel update||``.

```blocks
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
    if (true) {
    }
})
```

## Kleiner dan

Sleep ``||logic:0 = 0||`` uit ``||logic:Logisch||`` op **waar**. Klik op **=** en kies **<**. Typ rechts **140**.

```blocks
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
    if (0 < 140) {
    }
})
```

Het teken **<** betekent **kleiner dan**.

## De y van de lift

Sleep ``||sprites:mySprite x||`` uit ``||sprites:Sprites||`` in het **linkergat**. Kies **lift**, klik op **x** en kies **y**.

```blocks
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
    }
})
```

**Wat staat er nu?** _Als de y van de lift kleiner is dan 140._ Dus: als de lift **boven** is.

## Omlaag

Klik met de rechtermuisknop op ``||sprites:stel lift vy (snelheid y) in op -30||`` en kies **Dupliceren**. Zet de kopie **in** het als-blok. Typ **30**, zonder min.

```blocks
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
})
```

## En beneden: omhoog

Klik met de rechtermuisknop op het **als-blok** en kies **Dupliceren**. Zet de kopie **eronder**, in ``||game:bij spel update||``. Kies **>** in plaats van **<**. Typ **232** in plaats van 140, en **-30** in plaats van 30.

```blocks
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
```

**Wat staat er nu?** _Als de lift beneden is (y groter dan 232), ga dan omhoog._

## Probeer het

Gaat de lift nu **op en neer**? Spring er maar op. Hmm, je valt er nog steeds doorheen. 🫠

## 🧩 Nu: op de lift staan @showdialog

**Wat:** Raakt je held de lift, dan zet je hem er **bovenop**. En je zet zijn valsnelheid op **0**.

**Waarom:** Zo blijft hij op de lift staan, en gaat hij mee omhoog en omlaag.

## Als je de lift raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**. Klik op het **tweede Player** en kies **Lift**.

```blocks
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
})
```

**otherSprite** is in dit blok de lift die je raakt.

## Onderkant van de held

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het nieuwe blok. Kies **held**. Klik op **x** en kies **onderaan**.

```blocks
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
    held.bottom = 0
})
```

## Bovenkant van de lift

Sleep ``||sprites:mySprite x||`` op de **0**. Klik op **x** en kies **bovenaan**. Sleep **otherSprite** uit het blok ``||sprites:op sprite overlapt||`` op **mySprite**.

```blocks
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
    held.bottom = otherSprite.top
})
```

**Wat staat er nu?** _De onderkant van je held komt op de bovenkant van de lift._ Hij staat erop! 🧍

## Niet meer vallen

Sleep nog een ``||sprites:stel mySprite x in op 0||`` **onder** het vorige blok. Kies **held** en **vy (snelheid y)**. Laat de **0** staan.

```blocks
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
    held.bottom = otherSprite.top
    held.vy = 0
})
```

**Waarom?** De zwaartekracht maakt je held steeds sneller. Op de lift moet die snelheid weer **0** worden.

## Probeer het

Spring op de lift. Blijf je staan? Ga je mee omhoog? 🛗

Spring nu eens van **onderen** tegen de lift. Hup, je staat er **meteen bovenop**. Dat is een beetje vals...

## 💡 Alleen als je valt @showdialog

Je held mag alleen op de lift landen als hij **naar beneden valt**. Springt hij omhoog, dan gaat hij er gewoon doorheen.

Valt hij naar beneden? Dan is **vy** groter dan **0**. Omhoog is min, weet je nog?

## Een vraag

Sleep ``||logic:als waar dan||`` in het lift-blok. Zet de **twee blokken** van de lift **in** het als-blok.

```blocks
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
    if (true) {
        held.bottom = otherSprite.top
        held.vy = 0
    }
})
```

## Groter dan

Sleep ``||logic:0 = 0||`` uit ``||logic:Logisch||`` op **waar**. Klik op **=** en kies **>**.

```blocks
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
    if (0 > 0) {
        held.bottom = otherSprite.top
        held.vy = 0
    }
})
```

Het teken **>** betekent **groter dan**.

## Val je?

Sleep ``||sprites:mySprite x||`` in het **linkergat**. Kies **held** en **vy (snelheid y)**.

```blocks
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
    }
})
```

**Wat staat er nu?** _Als held vy groter is dan 0._ Dus: als je held **valt**.

## Probeer het

Spring van onderen tegen de lift: nu ga je erdoorheen. Land er van **boven** op: je blijft staan. 👍

Druk eens op de **spatiebalk** (knop **A**) als je op de lift staat. Je springt niet! Je held staat namelijk niet op een **muur**.

## 🧩 Nu: springen vanaf de lift @showdialog

**Wat:** Sta je op de lift en hou je **A** ingedrukt? Dan spring je.

**Waarom:** Boven moet je van de lift af springen, naar de overkant.

## Is A ingedrukt?

Sleep nog een ``||logic:als waar dan||`` **onderaan** in het als-blok van de lift.

```blocks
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
        if (true) {
        }
    }
})
```

## Knop A

Klik op ``||controller:Controller||``. Sleep ``||controller:als A knop ingedrukt||`` op **waar**. Let op: dit blok is **rond** en past op **waar**.

```blocks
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
        }
    }
})
```

Dit blok vraagt: wordt **A** nu ingedrukt? Ja of nee.

## Spring!

Klik met de rechtermuisknop op het blok ``||sprites:stel held vy (snelheid y) in op -200||`` in het A-blok en kies **Dupliceren**. Zet de kopie **in** het nieuwe als-blok.

```blocks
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

## Speel!

Klik op het **rondje met het pijltje**. Spring op de lift, ga mee naar boven en spring met de **spatiebalk** (knop **A**) naar de **overkant**. Lukt het? 🎉

## Klaar! @showdialog

Je hebt een **lift** gebouwd met een **eigen sprite-type**, een snelheid die **omdraait** en een held die erop kan **staan**. 🌟

In de **volgende les** komen er **sleutels**, **deuren** en een **finishvlag**!

🔑 **Geheime code: LIFTKNOP**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat de lift **hoger** gaan: verander **140** in een kleiner getal. Hoe hoog kan hij?
2. Maak een **tweede lift**: een nieuwe sprite van type **Lift** op een andere plek. Je kunt er meteen op staan. Hoe kan dat?
3. Laat de lift **heen en weer** gaan in plaats van op en neer. Gebruik **vx** in plaats van **vy**.

```template
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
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
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
