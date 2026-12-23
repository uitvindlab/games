# Les 32: De eindbaas, deel 2

## Welkom! @showdialog

Hoi! Dit is **deel 2** van de eindbaas. Je bouwt verder aan je spel uit **les 31**. 👾

Vandaag krijgt de baas **drie fases**:
1. **Fase 1:** hij zweeft heen en weer.
2. **Fase 2:** hij is **boos**, snel, en hij gaat **terugschieten**!
3. **Fase 3:** hij **brandt** en roept **hulpjes** die op je af komen.

Jij krijgt **3 levens**. Pas op!

## Je spel staat klaar

Je eindbaas uit les 31 staat al in het werkveld. Speel hem even. Weet je nog hoe het werkt? Vlieg met de **pijltjes**. Druk op de **spatiebalk** (knop **A**) om te schieten.

Heb je in les 31 zelf een schip en een baas getekend? Teken ze dan gerust opnieuw.

## 🧩 Nu: jouw levens @showdialog

**Wat:** Jij krijgt **3 levens**. Raakt een kogel of een hulpje je schip, dan ben je er een kwijt.

**Waarom:** Als de baas terugschiet, moet dat ook **pijn** doen!

## Drie levens

Sleep ``||info:zet leven op 3||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Zie je de **hartjes** linksboven? ❤️ Zijn ze op, dan zie je **Helaas!** Dat bericht staat er al.

## Als je geraakt wordt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

Alles wat jou pijn doet, wordt straks soort **Enemy**: de kogels én de hulpjes.

## Weg ermee

Sleep ``||sprites:vernietig mySprite||`` **in** het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Au!

Sleep ``||info:verander leven met -1||`` eronder.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Klap!

Sleep ``||scene:cameratrilling met 4 pixels voor 500 ms||`` uit ``||scene:Scène||`` eronder. Typ **300**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
```

## 🧩 Nu: fase 2 schiet terug @showdialog

**Wat:** Elke seconde **schiet** de baas een kogel. Maar **alleen** als hij in fase 2 of hoger is.

**Waarom:** Daarvoor heb je in les 31 de variabele **fase** gemaakt. Nu ga je hem gebruiken! 🎯

## Elke seconde

Sleep ``||game:bij spel update elke 500 ms||`` uit ``||game:Spel||`` naar een **lege plek**. Typ **1000**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
})
```

## Als...

Sleep ``||logic:als waar dan||`` **in** het nieuwe blok.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (true) {
    }
})
```

## ...fase 2 of hoger

Sleep ``||logic:0 < 0||`` op **waar**. Zet ``||variables:fase||`` op de **eerste** 0. Klik op **<** en kies **≥**. Typ **2**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
    }
})
```

**≥** betekent: **groter dan of gelijk aan**. Dus fase **2**, of fase **3**. Zo schiet de baas ook in fase 3 nog door.

## Een kogel

Sleep ``||sprites:stel projectile in op projectiel van mySprite met vx vy||`` **in** het als-blok. Kies **baas**. Maak een **nieuwe variabele**: **kogel**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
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
        `, baas, 50, 50)
    }
})
```

## Teken een kogel

Klik op het **grijze vakje** in het kogel-blok. Teken een **klein rood bolletje**. Klik op **Klaar**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 50, 50)
    }
})
```

## Naar beneden

Typ bij **vx** een **0** en bij **vy** **60**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
    }
})
```

**vy 60** is naar **beneden**, naar jou toe!

## Een vijand

Sleep ``||sprites:stel mySprite in op soort Player||`` **onder** het kogel-blok. Kies **kogel** en **Enemy**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
    }
})
```

**Waarom?** Een projectiel is soort **Projectile**, net als jouw laser. Dan zou de kogel de **baas zelf** raken! Als **Enemy** doet hij alleen **jou** pijn.

## Probeer het

Schiet de baas tot zijn balk **half** is. Wordt hij rood? Schiet hij nu **kogels** naar beneden? Ontwijk ze! 💨

## Mikken

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het soort-blok. Kies **kogel**, klik op **x** en kies **vx (snelheid x)**. Sleep ``||math:0 - 0||`` op de **0**. Zet ``||sprites:schip x||`` op de eerste 0 en ``||sprites:baas x||`` op de tweede 0.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
```

**Hoe werkt dat?** Staat jouw schip **rechts** van de baas, dan is _schip x - baas x_ een **plus**-getal. Dan vliegt de kogel naar **rechts**. Staat je schip links? Dan wordt het **min**, en vliegt hij naar links. De baas **mikt** op jou! 🎯

## 🧩 Nu: fase 3 @showdialog

**Wat:** Heeft de baas nog **5** levens, dan gaat hij **branden**. Elke 2 seconden roept hij een **hulpje** dat op jou af komt.

## Nog 5 levens?

Klik met de **rechter muisknop** op het **=**-blokje in ``||logic:als baasLeven = 10||`` en kies **Dupliceren**. Sleep een nieuw ``||logic:als waar dan||`` **onder** dat als-blok, zet de kopie op **waar** en typ **5**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
```

## Fase 3

Sleep ``||variables:stel fase in op||`` **in** het nieuwe als-blok. Typ **3**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
```

## In brand

Sleep ``||sprites:mySprite start spuiten effect||`` **onder** het fase-blok. Kies **baas** en kies het effect **vuur**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
```

Het vuur blijft branden. Zo zie je meteen: de baas is in **fase 3**! 🔥

## Elke 2 seconden

Sleep nog een ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **2000**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
})
```

## Alleen in fase 3

Sleep ``||logic:als waar dan||`` erin. Zet er ``||logic:0 = 0||`` op met ``||variables:fase||`` = **3**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
    }
})
```

## Een hulpje

Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** het als-blok. Maak een **nieuwe variabele**: **hulpje**. Klik op **Player** en kies **Enemy**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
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
    }
})
```

## Teken een hulpje

Klik op het **grijze vakje** in het hulpje-blok. Teken een **klein monstertje**. Klik op **Klaar**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
    }
})
```

## Uit de baas

Sleep ``||sprites:verplaats mySprite naar x y||`` eronder. Kies **hulpje**. Zet ``||sprites:baas x||`` op de **x** en ``||sprites:baas y||`` op de **y**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
        hulpje.setPosition(baas.x, baas.y)
    }
})
```

Het hulpje komt precies **uit de baas** gekropen.

## Achter je aan

Sleep ``||sprites:zet myEnemy volg mySprite||`` eronder. Kies **hulpje** en **schip**. Klik op het **plusje** en typ **40**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
        hulpje.setPosition(baas.x, baas.y)
        hulpje.follow(schip, 40)
    }
})
```

## 🧩 Nu: terugschieten @showdialog

**Wat:** Raakt jouw laser een **hulpje** of een **kogel**, dan verdwijnen ze **allebei**.

**Waarom:** Zo kun je je verdedigen. Schiet de hulpjes weg voordat ze bij je zijn!

## Laser raakt vijand

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies **Projectile** en **Enemy**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
        hulpje.setPosition(baas.x, baas.y)
        hulpje.follow(schip, 40)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Laser op

Sleep ``||sprites:vernietig mySprite||`` erin. Sleep **sprite** op **mySprite**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
        hulpje.setPosition(baas.x, baas.y)
        hulpje.follow(schip, 40)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
})
```

## Pang!

Sleep nog een ``||sprites:vernietig mySprite||`` eronder. Sleep **otherSprite** op **mySprite**. Klik op het **plusje** en kies het effect **uiteenvallen**. Typ **200** bij ms.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
        hulpje.setPosition(baas.x, baas.y)
        hulpje.follow(schip, 40)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
})
```

Kies het effect dat jij het mooist vindt. 💥

## Meer tijd

Het gevecht is nu zwaarder. Typ in het blok ``||info:start aftellen 60 (s)||`` het getal **90**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
let kogel: Sprite = null
let hulpje: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(90)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 5) {
        fase = 3
        baas.startEffect(effects.fire)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    if (fase >= 2) {
        kogel = sprites.createProjectileFromSprite(img`
        . 2 2 .
        2 5 5 2
        2 5 5 2
        . 2 2 .
        `, baas, 0, 60)
        kogel.setKind(SpriteKind.Enemy)
        kogel.vx = schip.x - baas.x
    }
})
game.onUpdateInterval(2000, function () {
    if (fase == 3) {
        hulpje = sprites.create(img`
        . . f f f f f f . .
        . f 2 2 2 2 2 2 f .
        f 2 2 1 2 2 1 2 2 f
        f 2 2 f 2 2 f 2 2 f
        f 2 2 2 2 2 2 2 2 f
        . f 2 2 2 2 2 2 f .
        . f 2 f 2 2 f 2 f .
        . f f . f f . f f .
        `, SpriteKind.Enemy)
        hulpje.setPosition(baas.x, baas.y)
        hulpje.follow(schip, 40)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
})
```

## Speel!

Vlieg met de **pijltjes**. Druk op de **spatiebalk** (knop **A**) om te schieten.

Haal de baas door **alle drie de fases** heen. Hoe ver kom jij? 👾🔥

## Klaar! @showdialog

Knap! Je eindbaas heeft nu **drie fases**. Hij wordt **sneller**, hij **mikt** op je en hij roept **hulpjes**. En alles hangt af van één variabele: **fase**. Zo maken echte spelmakers hun eindbazen! 🌟

🔑 **Geheime code: VUURSPUWER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat de baas in fase 3 **sneller** schieten: maak een tweede schiet-blok voor **fase = 3**, met een kortere tijd.
2. Geef de baas in fase 3 een **derde** plaatje.
3. Laat jouw schip even **vonken** als je geraakt wordt. Zoek een effect bij ``||sprites:mySprite start spuiten effect||`` en zet een tijd erbij.

```template
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
    balk.top = 14
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
let fase: number = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 108)
controller.moveSprite(schip, 100, 0)
schip.setStayInScreen(true)
let baas = sprites.create(img`
    . . . . . . . f f f f f f f f f f . . . . . . .
    . . . . . f f a a a a a a a a a a f f . . . . .
    . . . . f a a a a a a a a a a a a a a f . . . .
    . . . f a a a a a a a a a a a a a a a a f . . .
    . . f a a 1 1 1 a a a a a a a a 1 1 1 a a f . .
    . . f a a 1 f f 1 a a a a a a 1 f f 1 a a f . .
    . f a a a 1 f f 1 a a a a a a 1 f f 1 a a a f .
    . f a a a a 1 1 a a a a a a a a 1 1 a a a a f .
    . f a a a a a a a a a a a a a a a a a a a a f .
    . f a a a a f f f f f f f f f f f f a a a a f .
    . f a a a a f 1 f 1 f 1 f 1 f 1 f 1 f a a a f .
    . . f a a a f f f f f f f f f f f f a a a f . .
    . . f a a a a a a a a a a a a a a a a a a f . .
    . . . f a a a f a a a a f a a a a f a a f . . .
    . . . f a a f . f a a f . f a a f . f a f . . .
    . . . . f f . . . f f . . . f f . . . f . . . .
    `, SpriteKind.Baas)
baas.setPosition(80, 30)
baas.setVelocity(30, 0)
baas.setBounceOnWall(true)
info.startCountdown(60)
game.setGameOverMessage(false, "Helaas!")
baasLeven = 20
game.setGameOverMessage(true, "Gewonnen!")
balk = sprites.create(img`
    . . . .
    . . . .
    . . . .
    . . . .
    `, SpriteKind.Balk)
tekenBalk()
fase = 1
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Baas, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    baasLeven += -1
    tekenBalk()
    if (baasLeven == 10) {
        fase = 2
        baas.setImage(img`
        . . . . . . . f f f f f f f f f f . . . . . . .
        . . . . . f f 2 2 2 2 2 2 2 2 2 2 f f . . . . .
        . . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . . .
        . . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . . .
        . . f 2 2 5 5 5 2 2 2 2 2 2 2 2 5 5 5 2 2 f . .
        . . f 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 f . .
        . f 2 2 2 5 f f 5 2 2 2 2 2 2 5 f f 5 2 2 2 f .
        . f 2 2 2 2 5 5 2 2 2 2 2 2 2 2 5 5 2 2 2 2 f .
        . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f .
        . f 2 2 2 2 f f f f f f f f f f f f 2 2 2 2 f .
        . f 2 2 2 2 f 5 f 5 f 5 f 5 f 5 f 5 f 2 2 2 f .
        . . f 2 2 2 f f f f f f f f f f f f 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 f . .
        . . . f 2 2 2 f 2 2 2 2 f 2 2 2 2 f 2 2 f . . .
        . . . f 2 2 f . f 2 2 f . f 2 2 f . f 2 f . . .
        . . . . f f . . . f f . . . f f . . . f . . . .
        `)
        baas.vx = baas.vx * 2
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```
