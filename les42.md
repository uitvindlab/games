# Les 42: Vissen vangen

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Vissen vangen**. 🎣

Je zit in een **bootje** op het water. Druk op **A** en je **haak** zakt naar beneden. Vang de vissen die voorbij zwemmen!

Een gewone vis is **1 punt**. Maar een snelle **goudvis** is **5 punten**! Hoeveel vang jij in een minuut?

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een bootje @showdialog

**Wat:** Je maakt blauw water met een bootje bovenaan. Het bootje vaart heen en weer met de pijltjes.

**Waarom:** Vanuit het bootje laat je straks je haak zakken.

## Blauw water

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **donkerblauw**.

```blocks
scene.setBackgroundColor(8)
```

Het hele scherm is nu een **zee**. 🌊

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je bootje is een sprite. Je haak en de vissen straks ook.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het achtergrond-blok.

```blocks
scene.setBackgroundColor(8)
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
```

**Wat doet dit blokje?** Het maakt een sprite en stopt hem in een doosje met de naam **mySprite**. Dat is Engels voor "mijn sprite".

## Teken een bootje

Klik op het **grijze vakje** in het blok. Teken een **bootje**, en klik op **Klaar**. ⛵

```blocks
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
```

**Tip:** teken het bootje onderaan in het vakje. Dan ligt het straks mooi op het water.

## Bovenaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **10** bij y.

```blocks
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
```

**y 10** is bijna helemaal **bovenaan**. Daar drijft je bootje.

## Varen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het **plusje** en typ bij **vy** een **0**.

```blocks
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
```

**vx** is de snelheid **opzij**, **vy** is **omhoog en omlaag**. Met **vy 0** vaart je bootje alleen **heen en weer**. Een boot kan niet onder water! ⛵

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
```

## Probeer het

Druk op de pijltjes naar **links** en **rechts**. Vaart je bootje heen en weer? ⛵

## 🧩 Nu: de haak @showdialog

**Wat:** Druk je op **A**, dan zakt er een **haak** uit je bootje naar beneden.

**Waarom:** Met de haak vang je straks de vissen!

## Als je op A drukt

Sleep ``||controller:op A knop ingedrukt||`` uit ``||controller:Controller||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf beweegt**. 🪝

Je haak zakt vanzelf naar beneden, en verdwijnt onderaan van het scherm. De computer ruimt hem dan **vanzelf** op. Je haak is dus een projectiel!

## Een haak

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van mySprite met vx vy||`` **in** het blok ``||controller:op A knop ingedrukt||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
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
        `, mySprite, 50, 50)
})
```

**van mySprite** betekent: de haak start bij je **bootje**.

## Teken een haak

Klik op het **grijze vakje** in het projectiel-blok. Teken een **haak** aan een lijntje, en klik op **Klaar**. 🪝

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 50, 50)
})
```

## Naar beneden

Typ bij **vx** een **0** en bij **vy** **80**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
})
```

**vx 0**: niet opzij. **vy 80**: rustig naar **beneden**.

## 💡 Een andere soort @showdialog

Elke sprite heeft een **soort**. Zo weet de computer wat iets is. 🏷️

Je haak is nu soort **Projectile**. Maar de vissen worden straks ook projectielen! Dan weet de computer niet meer wat de haak is en wat een vis.

Daarom maak je de haak soort **Player**, net als je bootje. Hij hoort bij **jou**.

## De haak hoort bij jou

Sleep ``||sprites:stel mySprite in op soort Player||`` **onder** het projectiel-blok. Kies **projectile** en laat **Player** staan.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
```

## Probeer het

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Zakt er een haak uit je bootje? Vaar heen en weer en gooi nog een paar keer uit. 🎣

## 🧩 Nu: vissen @showdialog

**Wat:** Elke seconde zwemt er een **vis** van rechts naar links, op een willekeurige diepte.

**Waarom:** Zonder vissen valt er niks te vangen!

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw. **1000 ms** is precies **1 seconde**.

## Elke seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **1000**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
})
```

## Een vis

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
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

## Teken een vis

Klik op het **grijze vakje**. Teken een **lichtblauwe vis** die naar **links** kijkt, en klik op **Klaar**. 🐟

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, 50, 50)
})
```

## Zwem naar links

Typ bij **vx** **-40** en bij **vy** een **0**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
})
```

**Een min bij vx** betekent: naar **links**. De vis start rechts en zwemt rustig naar links.

## Op elke diepte

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok. Kies **projectile**. Klik op **x** en kies **y**. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **40** en **110**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
```

Elke vis zwemt nu op een **andere diepte**. Maar nooit bovenaan bij je boot. 🎲

## Probeer het

Zwemmen er vissen voorbij? Gooi je haak uit. Raak je een vis, dan gebeurt er nog niks...

## 🧩 Nu: vangen @showdialog

**Wat:** Raakt je haak een vis, dan is de vis **gevangen**: hij verdwijnt en je krijgt een **punt**.

**Waarom:** Daar draait het spel om! 🐟

Je haak is soort **Player**. Een vis is soort **Projectile**.

## Als de haak een vis raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

## Gevangen!

Sleep ``||sprites:vernietig mySprite||`` **in** het overlap-blok. Sleep het blokje **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

**otherSprite** is de **andere** sprite: de vis die je vangt.

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
```

## Probeer het

Vang een paar vissen. Verdwijnen ze? Krijg je **punten**? 🎣

## 🧩 Nu: goudvissen @showdialog

**Wat:** Om de 3 seconden zwemt er een **goudvis** voorbij. Die is snel, en hij is **5 punten** waard! ✨

**Waarom:** Zo is niet elke vis even veel waard. Ga je voor de makkelijke vis, of waag je een gok op de goudvis?

## Een kopie

Klik met de **rechter muisknop** op het blok ``||game:bij spel update elke 1000 ms||`` en kies **Dupliceren**. Zet de kopie op een **lege plek**, en typ **3000**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
```

**3000 ms** is **3 seconden**. Goudvissen zijn zeldzaam.

## Teken een goudvis

Klik in de **kopie** op het plaatje van de vis. Maak er een **gele goudvis** van die naar **rechts** kijkt, en klik op **Klaar**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
```

## Snel naar rechts

Typ in de kopie bij **vx** het getal **70**. Zonder min!

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
})
```

Zonder min gaat de goudvis naar **rechts**. Hij start links en zwemt **snel**. 💨

## Een gouden soort

Sleep ``||sprites:stel mySprite in op soort Player||`` **onderaan** in de kopie. Kies **projectile** en kies **Food**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
```

Nu weet de computer: dit is geen gewone vis. **Food** is Engels voor eten. Lekker!

## Als je een goudvis vangt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Food**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

## Weg met de goudvis

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Vijf punten

Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok. Typ **5**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
```

Een goudvis is **5 keer** zoveel waard als een gewone vis! 🏆

## 🧩 Nu: een minuut vissen @showdialog

**Wat:** Je hebt **60 seconden**. Daarna zie je hoeveel punten je hebt.

**Waarom:** Zo wordt het spannend. Hoeveel vang jij in een minuut?

## Start de klok

Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **60**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(60)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
```

Bovenaan komt een **klok** die terugtelt van **60** naar **0**. ⏱️

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` naar een **lege plek**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(60)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
info.onCountdownEnd(function () {
})
```

## Klaar met vissen

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het blok ``||info:op einde van het aftellen||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(60)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(8)
let mySprite = sprites.create(img`
    . . . . . . f . . . . . . . . .
    . . . . . . f f . . . . . . . .
    . . . . . . f 1 f . . . . . . .
    . . . . . . f 1 1 f . . . . . .
    . . . . . . f 1 1 1 f . . . . .
    . . . . . . f 1 1 1 1 f . . . .
    . . . . . . f f f f f f . . . .
    e e e e e e e e e e e e e e e e
    . e 4 4 4 4 4 4 4 4 4 4 4 4 e .
    . . e e e e e e e e e e e e . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 10)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(60)
game.setGameOverMessage(true, "Gewonnen!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f .
        . . f .
        . . f .
        . 2 2 2
        . 2 2 2
        . . f .
        . . f .
        f . f .
        f . f .
        f f . .
        `, mySprite, 0, 80)
    projectile.setKind(SpriteKind.Player)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 9 9 9 9 . . . .
        . . 9 9 9 9 9 9 9 9 . 9
        . 9 f 9 9 9 9 9 9 9 9 9
        9 9 9 9 9 9 9 9 9 9 . 9
        . 9 9 9 9 9 9 9 9 9 9 .
        . . 9 9 9 9 9 9 9 9 . .
        `, -40, 0)
    projectile.y = randint(40, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(3000, function () {
    projectile = sprites.createProjectileFromSide(img`
        4 . . . . . 5 5 5 5 . . . . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 4 5 5 5 5 5 5 5 5 f 5 5 . . .
        4 4 5 5 5 5 5 5 5 5 1 5 5 5 . .
        4 4 5 5 5 5 5 5 5 5 5 5 5 . . .
        4 4 . . 5 5 5 5 5 5 5 5 . . . .
        4 . . . . . 5 5 5 5 . . . . . .
        `, 70, 0)
    projectile.y = randint(40, 110)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(5)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Vaar met de pijltjes. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. 🎣🐟

Hoeveel punten vang jij in een minuut? Speel nog een keer: verbreek je je **eigen record**?

## Klaar! @showdialog

Beet! Je hebt een **haak** gemaakt die vanuit je boot zakt, en vissen met een **verschillende waarde**. 🌟

🔑 **Geheime code: HENGELAAR**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat een **kwal** zwemmen. Vang je die, dan gaan er **3 punten af**. Gebruik de soort **Enemy**.
2. Laat je haak sneller zakken: zet **vy** op **120**.
3. Maak gooien minder makkelijk: laat elke haak **1 punt** kosten. Zet een ``||info:verander score met -1||`` in het A-blok.
