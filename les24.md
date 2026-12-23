# Les 24: Ruimteschieter met power-ups

## Welkom! @showdialog

Je ruimteschieter uit **les 23** krijgt vandaag **power-ups**! ⚡🛡️

Een **power-up** is iets wat je oppakt en waardoor je **even sterker** wordt.

- Een **bliksem** laat je 5 seconden **supersnel** schieten.
- Een **schild** vangt de volgende alien op die je raakt.

Maar pas op: elke golf aliens gaat **sneller** dan de vorige! 👾

## Je spel staat klaar

Je ruimteschieter uit les 23 staat al in het werkveld. Speel hem nog één keer zoals hij nu is. Hoeveel punten haal je?

## 🧩 Nu: steeds sneller @showdialog

**Wat:** Na elke golf gaan de aliens een beetje **sneller**.

**Waarom:** Zo wordt het spel steeds **spannender**. Hoe lang hou jij het vol?

Daarvoor maak je een **variabele**: een doosje met een getal erin, dat je kunt **veranderen**.

## Een doosje voor de snelheid

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Noem hem **vijandSnelheid** en klik op **Ok**. Sleep ``||variables:stel vijandSnelheid in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

In het doosje zit nu **30**: de snelheid van de aliens.

## De aliens lezen het doosje

Sleep het blokje ``||variables:vijandSnelheid||`` uit ``||variables:Variabelen||`` op de **30** bij **vy**, in het alien-blok (``||variables:stel vijand in op projectiel van zijkant||``).

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

Nu vliegen de aliens zo snel als wat er **in het doosje** zit.

## Elke golf sneller

Sleep ``||variables:verander vijandSnelheid met 1||`` **onderaan** in ``||game:bij spel update elke 3000 ms||``, **onder** het blok ``||loops:voor index||``. Typ **5**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

Na elke golf komt er **5** bij. De eerste golf vliegt 30, de tweede 35, de derde 40... 🚀

## Probeer het

Speel een tijdje. Gaan de golven steeds **sneller**? Vanaf een tijdje wordt het echt moeilijk! 😅

## 🧩 Nu: de bliksem @showdialog

**Wat:** Om de 8 seconden valt er een **bliksem**. Pak je hem, dan schiet je **5 seconden** heel snel.

**Waarom:** Met snel schieten haal je een hele golf neer!

Hoe snel je schiet, staat nu in ``||loops:pauzeer 200 ms||``. Dat getal maak je ook een **doosje**. Dan kan de bliksem het veranderen.

## Een doosje voor schieten

Maak een variabele **schiettijd**. Sleep ``||variables:stel schiettijd in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **200**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Wachten met het doosje

Sleep het blokje ``||variables:schiettijd||`` op de **200** in ``||loops:pauzeer 200 ms||``, in het blok ``||loops:de hele tijd||``.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

Je schip schiet nog even snel als eerst. Maar nu kan het spel de schiettijd **veranderen**.

## Om de 8 seconden

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **8000**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
})
```

## Een bonus

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het nieuwe blok. Klik op het pijltje bij de naam, kies **Nieuwe variabele...** en typ **bonus**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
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
        `, 50, 50)
})
```

## Teken een bliksem

Klik op het **grijze vakje**. Teken een gele **bliksem**, en klik op **Klaar**. ⚡

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 50, 50)
})
```

## Vallen

Typ bij **vx** een **0** en bij **vy** **40**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
})
```

## Ergens in de lucht

Sleep ``||sprites:stel mySprite x in op 0||`` **onderaan** in het blok ``||game:bij spel update elke 8000 ms||``. Kies **bonus**. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||``. Typ **10** en **150**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
})
```

## 💡 Een nieuwe soort @showdialog

Weet je nog wat een **soort** is? Player, Enemy, Projectile... 🏷️

De bliksem is iets nieuws. Als je hem pakt, moet er **iets anders** gebeuren dan bij een alien. Daarom krijgt hij een **eigen soort**: **Bliksem**.

## Soort Bliksem

Sleep ``||sprites:stel mySprite in op soort Player||`` **onderaan** in het blok ``||game:bij spel update elke 8000 ms||``. Kies **bonus**. Klik op **Player** en kies **Voeg een nieuwe kind toe...** (kind is Engels voor soort). Typ **Bliksem** en bevestig.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
```

## Als je de bliksem pakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Bliksem**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
})
```

## Weg met de bliksem

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Supersnel

Sleep ``||variables:stel schiettijd in op 0||`` **onder** het vernietig-blok. Typ **50**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
})
```

**50 ms** wachten is heel kort. Nu schiet je **20** lasers per seconde! ⚡⚡⚡

## 5 seconden

Sleep ``||loops:pauzeer 100 ms||`` uit ``||loops:Lussen||`` **onder** het schiettijd-blok. Typ **5000**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
})
```

**5000 ms** is **5 seconden**. Zo lang blijf je supersnel schieten.

## Weer gewoon

Sleep nog een ``||variables:stel schiettijd in op 0||`` **onderaan** in het overlap-blok. Typ **200**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
```

Na 5 seconden schiet je weer **gewoon**. Een power-up is maar **even**!

## Probeer het

Wacht op een **bliksem** en vang hem met je schip. Hou de **spatiebalk** ingedrukt om te schieten. Schiet je nu **supersnel**? ⚡

## 🧩 Nu: het schild @showdialog

**Wat:** Om de 13 seconden valt er een **schild**. Pak je het, dan krijg je een **gloed** om je schip. Raakt een alien je, dan ben je je **schild** kwijt in plaats van een **leven**.

**Waarom:** Zo kun je een foutje maken zonder een hartje te verliezen. 🛡️

Het schild valt net als de bliksem. Dus je maakt een **kopie**!

## Een kopie

Klik met de **rechter muisknop** op het blok ``||game:bij spel update elke 8000 ms||``. Kies **Dupliceren**. Zet de kopie op een **lege plek**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
```

## Om de 13 seconden

Typ in de **kopie** bij **ms** het getal **13000**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
```

**13 seconden**. Het schild is **zeldzamer** dan de bliksem.

## Teken een schild

Klik in de **kopie** op het plaatje van de **bliksem**. Maak er een blauw **schild** van, en klik op **Klaar**. 🛡️

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
```

## Soort Schild

Klik in de kopie op **Bliksem** bij ``||sprites:stel bonus in op soort||``. Kies **Voeg een nieuwe kind toe...** Typ **Schild** en bevestig.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
```

## Een doosje: heb je een schild?

Maak een variabele **heeftSchild**. Sleep ``||variables:stel heeftSchild in op 0||`` uit ``||variables:Variabelen||`` **onderaan** in ``||loops:bij opstarten||``. Sleep dan ``||logic:onwaar||`` uit ``||logic:Logisch||`` op de **0**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
```

In dit doosje zit geen getal, maar **waar** of **onwaar**: _heb je een schild, ja of nee?_ Aan het begin: **onwaar**, nee.

## Als je het schild pakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Schild**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
})
```

## Weg met het schild-plaatje

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Je hebt een schild

Sleep ``||variables:stel heeftSchild in op 0||`` **onderaan** in het overlap-blok. Sleep ``||logic:waar||`` uit ``||logic:Logisch||`` op de **0**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
})
```

**Let op:** in de hint zie je ``||variables:stel heeftSchild in op onwaar||`` in ``||loops:bij opstarten||`` vanaf nu **niet** meer. Laat dat blok gewoon staan: het hoort erbij!

## Een gloed

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:mySprite start spuiten effect||`` **onderaan** in het overlap-blok. Klik op **spuiten** en kies **halo**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
    mySprite.startEffect(effects.halo)
})
```

Een **halo** is een gloed om je schip. Zo zie je dat je een schild hebt. ✨

## 💡 Als ... anders @showdialog

Raakt een alien je schip, dan zijn er nu **twee** mogelijkheden:

- **Heb** je een schild? Dan ben je je **schild** kwijt.
- **Anders** ben je een **leven** kwijt.

Daarvoor is het blok ``||logic:als waar dan anders||``. Wat bij **dan** staat, gebeurt als het **waar** is. Wat bij **anders** staat, gebeurt als het **niet** waar is. 🔀

## Als ... anders

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan anders||`` **onderaan** in het blok ``||sprites:op sprite van type Player overlapt met otherSprite van type Enemy||``.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    if (true) {
    } else {
    }
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
    mySprite.startEffect(effects.halo)
})
```

## Anders: een leven eraf

Sleep het blok ``||info:verander leven met -1||`` **in** het gat bij **anders**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (true) {
    } else {
        info.changeLifeBy(-1)
    }
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
    mySprite.startEffect(effects.halo)
})
```

**Let op:** je **verplaatst** het blok dat er al stond. Je maakt geen nieuw blok.

## Heb je een schild?

Sleep het blokje ``||variables:heeftSchild||`` uit ``||variables:Variabelen||`` op het woord **waar** in het **als**-blok.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (heeftSchild) {
    } else {
        info.changeLifeBy(-1)
    }
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
    mySprite.startEffect(effects.halo)
})
```

Nu staat er: _als heeftSchild, dan..._ Dus: **als je een schild hebt**.

## Schild kapot

Sleep ``||variables:stel heeftSchild in op 0||`` in het gat bij **dan**. Sleep ``||logic:onwaar||`` op de **0**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (heeftSchild) {
        heeftSchild = false
    } else {
        info.changeLifeBy(-1)
    }
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
    mySprite.startEffect(effects.halo)
})
```

Je schild heeft de alien opgevangen. Nu is het **op**.

## Gloed uit

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:verwijder effecten op mySprite||`` **onder** het blok ``||variables:stel heeftSchild in op onwaar||``, nog bij **dan**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
let bonus: Sprite = null
namespace SpriteKind {
    export const Bliksem = SpriteKind.create()
    export const Schild = SpriteKind.create()
}
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let vijandSnelheid = 30
let schiettijd = 200
let heeftSchild = false
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(schiettijd)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, vijandSnelheid)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
    vijandSnelheid += 5
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (heeftSchild) {
        heeftSchild = false
        effects.clearParticles(mySprite)
    } else {
        info.changeLifeBy(-1)
    }
})
game.onUpdateInterval(8000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . . . . . . 5 5 5
        . . . . . 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 5 5 5 5 5
        . 5 5 5 5 5 5 4 .
        . . . . 5 5 4 . .
        . . . 5 5 4 . . .
        . . 5 5 4 . . . .
        . 5 5 4 . . . . .
        . 5 4 . . . . . .
        5 . . . . . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Bliksem)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bliksem, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    schiettijd = 50
    pause(5000)
    schiettijd = 200
})
game.onUpdateInterval(13000, function () {
    bonus = sprites.createProjectileFromSide(img`
        . 8 8 8 8 8 8 8 8 .
        8 9 9 9 9 9 9 9 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 9 9 9 9 1 9 8
        8 9 1 1 1 1 1 1 9 8
        8 9 9 9 9 9 9 9 9 8
        . 8 9 9 9 9 9 9 8 .
        . . 8 9 9 9 9 8 . .
        . . . 8 9 9 8 . . .
        . . . . 8 8 . . . .
        `, 0, 40)
    bonus.x = randint(10, 150)
    bonus.setKind(SpriteKind.Schild)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Schild, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    heeftSchild = true
    mySprite.startEffect(effects.halo)
})
```

De gloed is weg. Zo zie je dat je **geen** schild meer hebt.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Vlieg met de pijltjes. Hou de **spatiebalk** ingedrukt om te schieten.

Pak de **bliksem** ⚡ en het **schild** 🛡️. Hoe lang hou jij het vol tegen de steeds snellere aliens?

## Klaar! @showdialog

Wat een spel! Je hebt **power-ups** gemaakt, met variabelen die **waar** of **onwaar** zijn, en het blok **als ... anders**. 🌟

🔑 **Geheime code: KRACHTVELD**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak een **hartje** als power-up dat je een **leven** terug geeft. Zoek ``||info:verander leven met -1||`` en maak er **1** van.
2. Laat de bliksem **10 seconden** duren in plaats van 5.
3. Speel een geluid als je een power-up pakt. Kijk bij ``||music:Muziek||``.

```template
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```
