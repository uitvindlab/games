# Les 31: De eindbaas, deel 1

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

Vandaag maak je een **eindbaas** met **fases**. Een fase is een **deel** van het gevecht. Hoe meer de baas geraakt is, hoe **bozer** hij wordt. 👾

Je ziet zijn levens in een **levensbalk** bovenaan. Die wordt korter bij elke treffer.

Dit is **deel 1**. In les 32 maak je de baas nog gevaarlijker.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: jouw ruimteschip @showdialog

**Wat:** Een ruimteschip onderaan dat **opzij** vliegt en met **A** schiet.

## De ruimte

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||`` en kies **zwart**.

```blocks
scene.setBackgroundColor(15)
```

## Sterren

Sleep ``||scene:start scherm confetti effect||`` **onder** het achtergrond-blok. Klik op **confetti** en kies **sterren**.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
```

Nu vliegen er sterren voorbij. Het lijkt alsof je schip **vliegt**. ✨

## Je schip

Sleep ``||variables:stel mySprite in op maak soort sprite||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **schip**.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let schip = sprites.create(img`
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
```

## Teken je schip

Klik op het **grijze vakje** en teken een ruimteschip met de **neus naar boven**. Klik op **Klaar**. 🚀

```blocks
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
```

## Onderaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schip**. Typ **80** bij x en **108** bij y.

```blocks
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
```

## Alleen opzij

Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schip**. Klik op het **plusje** en typ **100** bij vx en **0** bij vy.

```blocks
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
```

Met **vy 0** kan je schip alleen naar **links** en **rechts**.

## Blijf in beeld

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schip**.

```blocks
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
```

## Knop A

Sleep ``||controller:op A knop ingedrukt||`` uit ``||controller:Controller||`` naar een **lege plek**.

```blocks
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Een laser

Sleep ``||sprites:stel projectile in op projectiel van mySprite met vx vy||`` **in** het A-blok. Kies **schip**. Maak een **nieuwe variabele**: **laser**.

```blocks
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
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
        `, schip, 50, 50)
})
```

## Teken de laser

Klik op het **grijze vakje** in het laser-blok. Teken een **smal geel streepje**. Klik op **Klaar**.

```blocks
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 50, 50)
})
```

## Recht omhoog

Typ bij **vx** een **0** en bij **vy** **-150**.

```blocks
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

**vy -150** is snel naar **boven**. Min is omhoog, plus is omlaag. ⬆️

## Probeer het

Vlieg heen en weer met de **pijltjes**. Druk op de **spatiebalk** (knop **A**) om te schieten. Zie je je lasers omhoog vliegen?

## 🧩 Nu: de eindbaas @showdialog

**Wat:** Bovenaan komt een **grote baas** die heen en weer zweeft.

**Waarom:** Daar moet je op schieten!

## De baas

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **baas**.

```blocks
let laser: Sprite = null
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
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Teken de baas

Klik op het **grijze vakje** in het baas-blok. Klik op de getallen **16x16** onderaan en maak hem **groter**, bijvoorbeeld **24** breed. Teken een **enge** baas. Klik op **Klaar**. 👾

```blocks
let laser: Sprite = null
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
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Soort Baas

Klik op **Player** in het baas-blok en kies **Voeg een nieuwe kind toe...** (kind betekent hier **soort**). Typ **Baas** en bevestig.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

**Waarom een eigen soort?** Een laser die de **baas** raakt, doet straks iets anders dan een laser die iets anders raakt.

## Bovenaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **baas**. Typ **80** bij x en **30** bij y.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Zweven

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` **onderaan** in ``||loops:bij opstarten||``. Kies **baas**. Typ **30** bij vx en **0** bij vy.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Heen en weer

Sleep ``||sprites:stel mySprite in op botsen tegen muur AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **baas**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

De rand van het scherm is ook een muur. Dus de baas **stuitert** heen en weer. ↔️

## 🧩 Nu: een minuut @showdialog

**Wat:** Je hebt **60 seconden** om de baas te verslaan. Lukt het niet, dan heb je verloren.

## Start de klok

Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **60**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` naar een **lege plek**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
info.onCountdownEnd(function () {
})
```

## Verloren

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **in** het blok ``||info:op einde van het aftellen||``. Klik op **WIN** zodat er **VERLIES** staat.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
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
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## 🧩 Nu: de baas raken @showdialog

**Wat:** De baas krijgt **20 levens**. Elke laser die hem raakt, kost hem er **1**. Bij **0** ontploft hij en win je.

## Levens van de baas

Klik op ``||variables:Variabelen||`` en maak een variabele: **baasLeven**. Sleep ``||variables:stel baasLeven in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **20**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
```

**Waarom een variabele?** Het ``||info:leven||``-blok is voor **jouw** levens. De baas krijgt zijn eigen doosje.

## Als een laser de baas raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies **Projectile** en **Baas**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
})
```

## Weg met de laser

Sleep ``||sprites:vernietig mySprite||`` **in** het overlap-blok. Sleep **sprite** uit de bovenkant van het blok op **mySprite**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
})
```

**sprite** is hier de **laser**. Die is op.

## Eentje minder

Sleep ``||variables:verander baasLeven met 1||`` **onder** het vernietig-blok. Typ **-1**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
})
```

## Op nul?

Sleep ``||logic:als waar dan||`` eronder. Sleep ``||logic:0 = 0||`` op **waar**. Sleep ``||variables:baasLeven||`` op de **linker** 0.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
    if (baasLeven == 0) {
    }
})
```

## Boem!

Sleep ``||sprites:vernietig mySprite||`` **in** het als-blok. Kies **baas**. Klik op het **plusje** en kies het effect **vuur**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
    }
})
```

## Gewonnen

Sleep ``||game:game over WIN||`` **onder** het vernietig-blok in het als-blok.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

## Jouw tekst als je wint

Klik met de **rechter muisknop** op het blok ``||game:gebruik bericht Helaas! voor VERLIES||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Klik op **VERLIES** zodat er **WIN** staat, en typ **Gewonnen!**

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. ✏️

## Probeer het

Druk op de **spatiebalk** (knop **A**) om te schieten. Raak de baas **20 keer**. Ontploft hij? 🔥

Je weet alleen niet hoe vaak je nog moet schieten. Daar is de **levensbalk** voor.

## 💡 Een levensbalk @showdialog

Een levensbalk is een **rode streep**. Hoe meer levens, hoe **langer** de streep. 📏

Jij maakt de streep zelf: een plaatje van **4 puntjes breed per leven**. Bij 20 levens is hij **80** breed. Bij 10 levens nog maar **40**.

Na elke treffer teken je de streep **opnieuw**. Dat doe je met een **functie**: een rijtje blokken met een **naam**. Je zet het één keer neer, en roept het aan waar je het nodig hebt. 📞

## Een sprite voor de balk

Maak een variabele: **balk**. Sleep ``||variables:stel balk in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Laat het plaatje **leeg**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    `, SpriteKind.Player)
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

## Soort Balk

Klik op **Player** in het balk-blok, kies **Voeg een nieuwe kind toe...** en typ **Balk**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Een balk is geen speler. Zo kan hij nergens tegenaan botsen.

## Een functie

Klik op **Geavanceerd** en dan op ``||functions:Functies||``. Klik op **Maak een functie...** Typ **tekenBalk** en klik op **Klaar**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Er staat nu een leeg blok ``||functions:functie tekenBalk||`` in het werkveld.

## Een nieuw plaatje

Sleep ``||sprites:zet mySprite afbeelding op||`` uit ``||sprites:Sprites||`` **in** de functie. Kies **balk**. Klik op **Geavanceerd**, dan op ``||images:Plaatjes||``. Sleep ``||images:create image width 0 height 0||`` op het grijze vakje.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(0, 0))
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

**create image** is Engels voor **maak een plaatje**. **width** is **breedte** en **height** is **hoogte**. Dit blok is nog niet vertaald.

## Hoe breed?

Sleep ``||math:0 × 0||`` uit ``||math:Rekenen||`` op de **breedte** (width). Zet ``||variables:baasLeven||`` op de eerste 0 en typ **4**. Typ bij **height** een **4**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Bij 20 levens is het plaatje **20 × 4 = 80** puntjes breed. En **4** puntjes hoog.

## Kleur het rood

Sleep ``||images:fill picture with||`` uit ``||images:Plaatjes||`` **onder** het afbeelding-blok. Sleep ``||sprites:mySprite afbeelding||`` uit ``||sprites:Sprites||`` op **picture**, kies **balk**. Klik op het **kleurenrondje** en kies **rood**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

**fill ... with** betekent **vul ... met**. Een nieuw plaatje is **doorzichtig**. Nu wordt het een rode streep.

## Altijd links beginnen

Sleep ``||sprites:stel mySprite x in op 0||`` **onderaan** in de functie. Kies **balk**. Klik op **x** en kies **links**. Typ **40**.

```blocks
namespace SpriteKind {
    export const Baas = SpriteKind.create()
    export const Balk = SpriteKind.create()
}
function tekenBalk () {
    balk.setImage(image.create(baasLeven * 4, 4))
    balk.image.fill(2)
    balk.left = 40
}
let laser: Sprite = null
let baasLeven: number = null
let balk: Sprite = null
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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

**Waarom?** Zo begint de streep altijd op dezelfde plek. Hij wordt alleen **korter** aan de rechterkant.

## Helemaal bovenaan

Sleep nog een ``||sprites:stel mySprite x in op 0||`` **onderaan** in de functie. Kies **balk**. Klik op **x** en kies **bovenaan**. Typ **14**.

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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Nu staat de streep bovenaan, **onder** de klok en **boven** de baas.

## Teken de balk

Klik op ``||functions:Functies||``. Sleep ``||functions:aanroep tekenBalk||`` **onderaan** in ``||loops:bij opstarten||``.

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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Zie je bovenaan de **rode streep**? Een functie doet pas iets als je hem **aanroept**. 📞

## Na elke treffer

Sleep nog een ``||functions:aanroep tekenBalk||`` **in** het overlap-blok van de baas, **onder** ``||variables:verander baasLeven met -1||``.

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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

Nu tekent de functie de streep **opnieuw** na elke treffer. Steeds een stukje korter!

## Probeer het

Druk op de **spatiebalk** (knop **A**) om te schieten. Wordt de rode balk **korter** bij elke treffer? 📉

## 🧩 Nu: fase 2 @showdialog

**Wat:** Heeft de baas nog **10** levens, dan wordt hij **boos**: hij wordt **rood** en vliegt **twee keer zo snel**.

**Waarom:** Zo wordt het gevecht steeds spannender. Bij echte spellen heet dat een **nieuwe fase**.

## Een variabele voor de fase

Maak een variabele: **fase**. Sleep ``||variables:stel fase in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **1**.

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
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

De baas begint in **fase 1**.

## Nog 10 levens?

Sleep ``||logic:als waar dan||`` in het overlap-blok van de baas, **onder** ``||functions:aanroep tekenBalk||``. Zet er ``||logic:0 = 0||`` op met ``||variables:baasLeven||`` = **10**.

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
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

## Fase 2

Sleep ``||variables:stel fase in op||`` **in** het nieuwe als-blok. Typ **2**.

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
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

## Een nieuw plaatje

Sleep ``||sprites:zet mySprite afbeelding op||`` **onder** het fase-blok. Kies **baas**.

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
        `)
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

**Tip:** het makkelijkst is: teken de baas opnieuw in het nieuwe vakje. Of klik in het vakje op **Mijn materialen**.

## Een boze baas

Klik op het **plaatje** in het nieuwe blok. Kleur de baas **rood** met **gele ogen**. Klik op **Klaar**. 😡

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
    }
    if (baasLeven == 0) {
        sprites.destroy(baas, effects.fire, 500)
        game.gameOver(true)
    }
})
```

## Twee keer zo snel

Sleep ``||sprites:stel mySprite vx (snelheid x) in op 0||`` **onder** het afbeelding-blok. Kies **baas**. Sleep ``||math:0 × 0||`` op de **0**. Zet ``||sprites:baas vx (snelheid x)||`` op de eerste 0 en typ **2**.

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

**Waarom niet gewoon 60?** Misschien vliegt de baas net naar **links**. Dan is zijn snelheid **-30**. Keer 2 is **-60**: dan blijft hij dezelfde kant op vliegen, alleen **sneller**.

## Speel!

Druk op de **spatiebalk** (knop **A**) om te schieten. Versla de baas binnen **60 seconden**. Let op de balk: bij de **helft** wordt hij rood en snel! 👾🔥

## Klaar! @showdialog

Knap! Je baas heeft een **levensbalk** die je zelf tekent met een **functie**. En hij heeft **twee fases**. In les 32 gaat hij **terugschieten** en roept hij **hulpjes**! 🌟

🔑 **Geheime code: MOEDERSCHIP**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de balk **groen** in fase 1 en **rood** in fase 2.
2. Laat de baas in fase 2 ook iets **zeggen**, zoals **Grrr!**
3. Zet bij het afvuren van een laser ``||scene:cameratrilling||`` voor een kleine schok.
