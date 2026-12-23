# Les 26: Tikkertje voor twee

## Welkom! @showdialog

Hoi! Vandaag maak je **tikkertje** voor **twee spelers**. 🏃🏃

**Rood** en **blauw** rennen over het grasveld. Eén van de twee is de **tikker**: die staat **in brand**! 🔥 Tikt de tikker de ander aan, dan wordt de **ander** de tikker.

Na **30 seconden** stopt het spel. Wie dan de tikker is, **verliest**!

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 💡 Twee spelers, één toetsenbord @showdialog

Jullie spelen samen op **één toetsenbord**. ⌨️

- **Speler 1** (rood) loopt met **W**, **A**, **S** en **D** (of de pijltjes). W is omhoog, A links, S omlaag en D rechts.
- **Speler 2** (blauw) loopt met **I**, **J**, **K** en **L**. I is omhoog, J links, K omlaag en L rechts.

Kijk maar: de vier toetsen liggen als **pijltjes** op het toetsenbord. Speler 1 links, speler 2 rechts.

Naast de spelcomputer zie je straks twee **poppetjes**: **rood** is speler 1, **blauw** is speler 2. Daarom krijgt speler 1 in dit spel de kleur rood.

## 🧩 Nu: speler 1 @showdialog

**Wat:** Een rood poppetje voor **speler 1**.

**Waarom:** Zonder spelers geen tikkertje!

## Een grasveld

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Kies **groen**.

```blocks
scene.setBackgroundColor(7)
```

## Speler rood

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het pijltje bij **mySprite**, kies **Nieuwe variabele...** en typ **rood**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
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

## Teken rood

Klik op het **grijze vakje**. Teken een poppetje met een **rood** shirt, en klik op **Klaar**. 🟥

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
```

## Lopen

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **rood**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
```

Dit blok luistert naar **speler 1**: **W**, **A**, **S** en **D** (of de pijltjes).

## Links beginnen

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies **rood**. Typ **20** bij x en **60** bij y.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
```

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **rood**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
```

## Probeer het

**Let op:** klik eerst één keer **op het scherm** van de spelcomputer. Dan luistert hij naar je toetsenbord.

Loop met **W**, **A**, **S** en **D**. Rent rood over het gras? 🏃

## 🧩 Nu: speler 2 @showdialog

**Wat:** Een blauw poppetje voor **speler 2**.

**Waarom:** Tikkertje doe je met z'n tweeën!

Blauw krijgt soort **Enemy**. Zo weet de computer straks wanneer rood en blauw **elkaar raken**.

## Speler blauw

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een nieuwe variabele **blauw**. Klik op **Player** en kies **Enemy**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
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
```

## Teken blauw

Klik op het **grijze vakje** van **blauw**. Teken een poppetje met een **blauw** shirt, en klik op **Klaar**. 🟦

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
```

**Tip:** maak blauw ongeveer even groot als rood. Dat is wel zo eerlijk!

## Speler 2 bestuurt

Klik op ``||controller:Controller||``. Sleep ``||controller:speler 2 verplaatst mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **blauw**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
```

Dit blok luistert naar **speler 2**: **I**, **J**, **K** en **L**.

## Rechts beginnen

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **blauw**. Typ **140** bij x en **60** bij y.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
```

## Ook in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **blauw**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
```

## Probeer het

Loop met **I**, **J**, **K** en **L**. Rent blauw ook? En rood nog steeds met **W A S D**? 🏃🏃

## 🧩 Nu: wie is de tikker? @showdialog

**Wat:** De computer onthoudt **wie de tikker is**. De tikker staat in **brand**. 🔥

**Waarom:** Dan zien jullie meteen wie er moet tikken en wie er moet rennen!

Je maakt een variabele **tikker**:

- **tikker = 1**: rood (speler 1) is de tikker.
- **tikker = 2**: blauw (speler 2) is de tikker.

## Blauw begint

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Noem hem **tikker**. Sleep ``||variables:stel tikker in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **2**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
```

Blauw (speler 2) is als eerste de tikker.

## Blauw staat in brand

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:mySprite start spuiten effect||`` **onderaan** in ``||loops:bij opstarten||``. Kies **blauw**. Klik op **spuiten** en kies **vuur**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
```

Kijk naar de spelcomputer. Zie je de **vlammen** bij blauw? 🔥

## 💡 Tikken @showdialog

Raken rood en blauw elkaar, dan **wisselt** de tikker:

- **Als** blauw de tikker was (**tikker = 2**), dan wordt **rood** de tikker.
- **Anders** was rood de tikker, en wordt **blauw** het.

Daarna gaan ze allebei terug naar hun **beginplek**. Zo kan de nieuwe tikker niet meteen terugtikken!

## Als ze elkaar raken

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Als ... anders

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan anders||`` **in** het overlap-blok.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (true) {
    } else {
    }
})
```

## Is het gelijk?

Sleep ``||logic:0 = 0||`` uit ``||logic:Logisch||`` op het woord **waar**. Sleep het blokje ``||variables:tikker||`` uit ``||variables:Variabelen||`` op de **eerste 0**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 0) {
    } else {
    }
})
```

Het teken **=** vraagt: _is het links **gelijk** aan rechts?_

## Was blauw de tikker?

Typ **2** in het **tweede** vakje.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
    } else {
    }
})
```

Nu staat er: _als tikker = 2_. Dus: **als blauw de tikker was**.

## Rood is de tikker

Sleep ``||variables:stel tikker in op 0||`` in het gat bij **dan**. Typ **1**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
    } else {
    }
})
```

## Blauw niet meer in brand

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:verwijder effecten op mySprite||`` **onder** het tikker-blok, nog bij **dan**. Kies **blauw**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
    } else {
    }
})
```

## Rood in brand

Sleep ``||sprites:mySprite start spuiten effect||`` **onder** het vorige blok, nog bij **dan**. Kies **rood**, en kies **vuur**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
    }
})
```

## Anders: blauw is de tikker

Sleep ``||variables:stel tikker in op 0||`` in het gat bij **anders**. Typ **2**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
    }
})
```

## Rood niet meer in brand

Sleep ``||sprites:verwijder effecten op mySprite||`` **onder** het tikker-blok, bij **anders**. Kies **rood**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
    }
})
```

## Blauw weer in brand

Sleep ``||sprites:mySprite start spuiten effect||`` **onder** het vorige blok, bij **anders**. Kies **blauw**, en kies **vuur**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
})
```

**Tip:** je kunt ook een blok **dupliceren** met de rechter muisknop, en dan de naam veranderen.

## Rood terug

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het hele **als**-blok, nog in het overlap-blok. Kies **rood**. Typ **20** en **60**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
})
```

**Let op:** dit blok staat **niet** bij dan of anders, maar **eronder**. Het gebeurt dus **altijd** na een tik.

## Blauw terug

Sleep nog een ``||sprites:verplaats mySprite naar x y||`` **onderaan** in het overlap-blok. Kies **blauw**. Typ **140** en **60**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
```

## Probeer het

Speel samen! Tik elkaar aan. Gaat het **vuur** naar de ander? Gaan jullie allebei terug naar je **beginplek**? 🔥

## 🧩 Nu: de klok @showdialog

**Wat:** Na **30 seconden** stopt het spel. Wie dan de tikker is, **verliest**.

**Waarom:** Zo moet je op het eind **snel** nog tikken! ⏱️

## Start de klok

Klik op ``||info:Info||``. Sleep ``||info:start aftellen 10 (s)||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
```

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` uit ``||info:Info||`` naar een **lege plek**.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
info.onCountdownEnd(function () {
})
```

## Wie is de tikker?

Sleep ``||logic:als waar dan anders||`` **in** het nieuwe blok.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
info.onCountdownEnd(function () {
    if (true) {
    } else {
    }
})
```

## Is rood de tikker?

Sleep ``||logic:0 = 0||`` op **waar**. Sleep ``||variables:tikker||`` op de **eerste 0**. Typ **1** in de tweede.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
info.onCountdownEnd(function () {
    if (tikker == 1) {
    } else {
    }
})
```

Nu staat er: _als tikker = 1_. Dus: **als rood de tikker is**. Dan heeft **blauw** gewonnen!

## Blauw wint

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` in het gat bij **dan**. Klik op **GAME OVER!** en typ **Blauw wint!**

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
info.onCountdownEnd(function () {
    if (tikker == 1) {
        game.setGameOverMessage(true, "Blauw wint!")
    } else {
    }
})
```

## Rood wint

Sleep nog een ``||game:gebruik bericht GAME OVER! voor WIN||`` in het gat bij **anders**. Typ **Rood wint!**

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
info.onCountdownEnd(function () {
    if (tikker == 1) {
        game.setGameOverMessage(true, "Blauw wint!")
    } else {
        game.setGameOverMessage(true, "Rood wint!")
    }
})
```

## Game over

Sleep ``||game:game over WIN||`` **onder** het hele **als**-blok, nog in ``||info:op einde van het aftellen||``.

```blocks
scene.setBackgroundColor(7)
let rood = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 2 2 2 2 2 2 f . .
    . f d 2 2 2 2 2 2 d f .
    . f f 2 2 2 2 2 2 f f .
    . . f c c c c c c f . .
    . . f c c f f c c f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Player)
controller.moveSprite(rood)
rood.setPosition(20, 60)
rood.setStayInScreen(true)
let blauw = sprites.create(img`
    . . . . f f f f . . . .
    . . . f 4 4 4 4 f . . .
    . . f 4 4 4 4 4 4 f . .
    . . f d d d d d d f . .
    . . f d f d d f d f . .
    . . f d d d d d d f . .
    . . . f d 2 2 d f . . .
    . . f 8 8 8 8 8 8 f . .
    . f d 8 8 8 8 8 8 d f .
    . f f 8 8 8 8 8 8 f f .
    . . f 9 9 9 9 9 9 f . .
    . . f 9 9 f f 9 9 f . .
    . . f e e . . e e f . .
    . . . f . . . . f . . .
    `, SpriteKind.Enemy)
controller.player2.moveSprite(blauw)
blauw.setPosition(140, 60)
blauw.setStayInScreen(true)
let tikker = 2
blauw.startEffect(effects.fire)
info.startCountdown(30)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    if (tikker == 2) {
        tikker = 1
        effects.clearParticles(blauw)
        rood.startEffect(effects.fire)
    } else {
        tikker = 2
        effects.clearParticles(rood)
        blauw.startEffect(effects.fire)
    }
    rood.setPosition(20, 60)
    blauw.setPosition(140, 60)
})
info.onCountdownEnd(function () {
    if (tikker == 1) {
        game.setGameOverMessage(true, "Blauw wint!")
    } else {
        game.setGameOverMessage(true, "Rood wint!")
    }
    game.gameOver(true)
})
```

Het spel stopt en laat zien **wie er gewonnen heeft**. 🏆

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. **Let op:** klik eerst één keer **op het scherm** van de spelcomputer. Dan luistert hij naar je toetsenbord.

- Rood (speler 1): **W**, **A**, **S** en **D** (of de pijltjes)
- Blauw (speler 2): **I**, **J**, **K** en **L**

Blauw begint als tikker. Ren weg, of tik! Wie is de tikker als de tijd op is? 🔥⏱️

## Klaar! @showdialog

Tikkie! Je hebt een spel voor **twee spelers** gemaakt met een **variabele** die onthoudt wie de tikker is, en **als ... anders** om te wisselen. 🌟

🔑 **Geheime code: AFGETIKT**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de tikker **sneller**: zet in ``||controller:verplaats mySprite met knoppen||`` de snelheid op **120** voor de tikker.
2. Speel een **geluid** bij elke tik. Kijk bij ``||music:Muziek||``.
3. Laat de **camera trillen** bij een tik. Zoek ``||scene:cameratrilling||``.
