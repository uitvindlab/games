# Les 15: Schietschijf

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Schietschijf**. 🎯

Bovenin schuift een **schietschijf** heen en weer. Onderaan staat jouw **kanon**. Druk op **A** en er vliegt een **pijl** omhoog. Raak!

Maar let op: elke pijl kost **1 punt**. Een raak schot geeft er **3**. Dus: goed mikken!

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een kanon @showdialog

**Wat:** Je maakt een kanon dat onderaan heen en weer schuift.

**Waarom:** Met het kanon schiet je straks op de schijf.

## Een blauwe lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **lichtblauw**.

```blocks
scene.setBackgroundColor(9)
```

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je kanon is een sprite. De schijf en elke pijl straks ook.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het achtergrond-blok.

```blocks
scene.setBackgroundColor(9)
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

## Teken een kanon

Klik op het **grijze vakje** in het blok. Teken een kanon dat naar **boven** wijst, en klik op **Klaar**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
```

**Tip:** een boog of een waterpistool mag ook!

## Lopen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

## Alleen opzij

Klik op het **plusje** in het blok ``||controller:verplaats mySprite met knoppen||``. Laat **vx** op **100** staan, en typ bij **vy** een **0**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
```

**vx** is de snelheid **opzij**, **vy** is **omhoog en omlaag**. Met **vy 0** kan je kanon alleen **links en rechts**. ↔️

## Naar de grond

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **110** bij y.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
```

**x 80** is het midden. **y 110** is bijna helemaal **onderaan**. Het scherm is 160 breed en 120 hoog.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
```

## Probeer het

Druk op de pijltjes naar **links** en **rechts**. Schuift je kanon heen en weer? ↔️

## 🧩 Nu: de schietschijf @showdialog

**Wat:** Je maakt een schijf die bovenin **heen en weer** schuift.

**Waarom:** Een schijf die stilstaat is te makkelijk. Hij moet bewegen!

## Nog een sprite

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let mySprite2 = sprites.create(img`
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

**Let op:** er staat nu **mySprite2** in het nieuwe blok. Die naam veranderen we zo.

## Een doosje voor de schijf

Klik op het pijltje bij **mySprite2** en kies **Nieuwe variabele...** Typ **schijf** en klik op **Ok**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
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

**Waarom een eigen naam?** Met een goede naam weet je meteen welke sprite wat is.

## Teken een schijf

Klik op het **grijze vakje** in het schijf-blok. Teken een ronde schijf met ringen: rood, wit, rood, en geel in het midden. Klik op **Klaar**. 🎯

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Player)
```

## 💡 Wat is een soort? @showdialog

Elke sprite heeft een **soort**. Zo weet de computer wat iets is. 🏷️

**Player** betekent **speler**: dat is je kanon. **Enemy** betekent **vijand**: dat wordt de schijf.

De pijlen worden straks vanzelf soort **Projectile** (projectiel).

## De schijf is het doel

Klik in het schijf-blok op het pijltje bij **Player** en kies **Enemy**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
```

## Bovenin

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schijf**, en typ **80** bij x en **20** bij y.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
```

**y 20** is bijna helemaal **bovenaan**. Ver weg van je kanon.

## Op weg!

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schijf**. Laat **vx** op **50** staan en typ bij **vy** een **0**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
```

**vx 50**: de schijf schuift naar **rechts**. **vy 0**: niet omhoog of omlaag.

## Probeer het

Kijk naar de schijf. Schuift hij naar rechts? Oei, nu schuift hij zo van het scherm af! 🙈

## 💡 Botsen @showdialog

Gooi een bal tegen een muur. Wat gebeurt er? Hij **stuitert terug**! 🏀

Met het blok ``||sprites:botsen tegen muur||`` doet een sprite hetzelfde. De rand van het scherm is de muur.

## Terug stuiteren

Sleep ``||sprites:stel mySprite in op botsen tegen muur AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schijf**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
```

Nu stuitert de schijf tegen de rand en gaat **terug**. Heen en weer, heen en weer.

## Probeer het

Schuift de schijf nu steeds **heen en weer**? 🎯

## 🧩 Nu: schieten @showdialog

**Wat:** Als je op **A** drukt, vliegt er een **pijl** uit je kanon omhoog.

**Waarom:** Zonder pijlen raak je niks!

Het blok ``||controller:op A knop ingedrukt||`` is net een **deurbel**. 🔔 Er gebeurt pas iets als jij **drukt**. Op je toetsenbord is **A** de **spatiebalk**.

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

**Let op:** dit blok zet je **niet** in bij opstarten. Het staat los, en wacht op jou.

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf vliegt**. 🏹

Net als een pijl van een boog: je schiet hem één keer weg, en hij vliegt zelf verder. Vliegt hij van het scherm af? Dan ruimt de computer hem **vanzelf** op.

## Een pijl

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van mySprite met vx vy||`` **in** het blok ``||controller:op A knop ingedrukt||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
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

**projectiel van mySprite** betekent: de pijl start **bij je kanon**.

## Teken een pijl

Klik op het **grijze vakje** in het projectiel-blok. Teken een kleine pijl die naar **boven** wijst, en klik op **Klaar**. 🏹

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 50, 50)
})
```

## Omhoog!

Typ bij **vx** een **0** en bij **vy** **-150**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
})
```

**Een min bij vy** betekent: **omhoog**. **150** is lekker snel. Hoe groter het getal, hoe sneller de pijl.

## Probeer het

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Vliegt er een pijl omhoog? Raak de schijf eens. De pijl vliegt er nog dwars doorheen...

## 🧩 Nu: raak! @showdialog

**Wat:** Raakt een pijl de schijf, dan verdwijnt de pijl en krijg je punten.

**Waarom:** Zo zie je hoe goed je mikt!

Als twee sprites elkaar raken, heet dat **overlappen**. 💥

## Als de pijl de schijf raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **eerste** pijltje **Projectile** en bij het **tweede** **Enemy**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

**Wat staat er nu?** _Als een projectiel een vijand raakt._ Dus: als je pijl de schijf raakt!

## Weg met de pijl

Sleep ``||sprites:vernietig mySprite||`` **in** het overlap-blok. Sleep dan het blokje **sprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
})
```

**Waarom sprite?** In dit overlap-blok is **sprite** de **pijl**, en **otherSprite** de schijf. De pijl moet weg, de schijf blijft.

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
```

## Probeer het

Schuif onder de schijf en schiet. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Krijg je een **punt** als je raakt? 🎯

Druk nu eens heel snel op A, steeds maar weer. Zo raak je altijd! Dat is valsspelen... 😉

## 🧩 Nu: goed mikken @showdialog

**Wat:** Elke pijl kost **1 punt**. Raak je, dan krijg je er **3**.

**Waarom:** Zo loont het niet meer om maar raak te schieten. Wie goed mikt, wint!

## Raak is 3 punten

Typ in het overlap-blok bij ``||info:verander score met||`` een **3**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(3)
})
```

## Een pijl kost een punt

Sleep nog een ``||info:verander score met 1||`` **onderaan** in ``||controller:op A knop ingedrukt||``. Typ **-1**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
    info.changeScoreBy(-1)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(3)
})
```

**Min 1** betekent: er gaat er **één af**. Mis je? Dan zakt je score.

## 🧩 Nu: 30 seconden @showdialog

**Wat:** Het spel duurt **30 seconden**. Daarna zie je je score.

**Waarom:** Zo wordt het spannend. Hoeveel punten haal je voordat de tijd op is?

## Start de klok

Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
info.startCountdown(30)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
    info.changeScoreBy(-1)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(3)
})
```

Bovenaan komt een **klok** die terugtelt van **30** naar **0**. ⏱️

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` uit ``||info:Info||`` naar een **lege plek**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
info.startCountdown(30)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
    info.changeScoreBy(-1)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(3)
})
info.onCountdownEnd(function () {
})
```

## Game over

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het blok ``||info:op einde van het aftellen||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
info.startCountdown(30)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
    info.changeScoreBy(-1)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(3)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Als de tijd op is, zie je je score. 🏅

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . . f b b f . . . . . .
    . . . . . f f b b f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 9 8 8 8 8 8 f . . .
    . . f 8 8 9 8 8 8 8 8 8 8 f . .
    . . f 8 8 8 8 8 8 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f f f f f f f f f f . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
let schijf = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 1 1 2 2 5 5 5 5 2 2 1 1 2 f
    f 2 2 1 2 2 5 5 5 5 2 2 1 2 2 f
    f 2 2 1 1 2 2 2 2 2 2 1 1 2 2 f
    . f 2 2 1 1 2 2 2 2 1 1 2 2 f .
    . f f 2 2 1 1 1 1 1 1 2 2 f f .
    . . f f 2 2 2 1 1 2 2 2 f f . .
    . . . f f 2 2 2 2 2 2 f f . . .
    . . . . . f f f f f f . . . . .
    `, SpriteKind.Enemy)
schijf.setPosition(80, 20)
schijf.setVelocity(50, 0)
schijf.setBounceOnWall(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    projectile = sprites.createProjectileFromSprite(img`
        . . f . .
        . f b f .
        f b b b f
        . . e . .
        . . e . .
        . . e . .
        . 2 e 2 .
        . 2 . 2 .
        `, mySprite, 0, -150)
    info.changeScoreBy(-1)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    info.changeScoreBy(3)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Schuif met de pijltjes en schiet met A. Mik goed! 🎯🏹

Hoeveel punten haal jij in 30 seconden?

## Klaar! @showdialog

Raak! Je hebt een sprite laten **stuiteren** en **projectielen** laten schieten. 🌟

🔑 **Geheime code: SCHERPSCHUTTER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de schijf **sneller**: zet **vx** op **80**.
2. Laat de schijf **Raak!** zeggen als je hem raakt. Zoek ``||sprites:mySprite zeg :)||`` en kies **otherSprite**.
3. Maak een **tweede schijf** die **lager** en **langzamer** heen en weer schuift.
