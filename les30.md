# Les 30: Sluipen langs de bewaker

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

Vandaag maak je **Sluipen in het museum**. In het museum staan **3 schatkisten**. Sluip erheen en maak ze open! 🗝️

Maar er loopt een **bewaker** rond. Hij loopt heen en weer. Kom je **te dichtbij**, dan ziet hij je en rent hij je **achterna**. Ben je ver genoeg weg, dan geeft hij het op.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: het museum en jij @showdialog

**Wat:** Je zet het museum neer en een held die je met de pijltjes bestuurt.

**Waarom:** Eerst een plek om te sluipen.

## Het museum

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **in** ``||loops:bij opstarten||``. Klik op het **grijze vakje**, klik op **Mijn materialen** en kies **museum**. Klik op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
```

Zie je de **3 schatkisten**? En de muurtjes waar je achter kunt schuilen? 🧱

## Je held

Sleep ``||variables:stel mySprite in op maak soort sprite||`` uit ``||sprites:Sprites||`` **onder** het tegelkaart-blok. Maak een **nieuwe variabele**: **held**. Teken je held, of kies er een bij **Gallerij**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
```

## Linksonder

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Typ **24** bij x en **104** bij y.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
```

## Sluipen

Sleep ``||controller:verplaats mySprite met knoppen||`` uit ``||controller:Controller||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Klik op het **plusje** en typ **60** en **60**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
```

**60** is niet zo snel. Sluipen gaat **rustig**. 🤫

## 🧩 Nu: een bewaker op ronde @showdialog

**Wat:** Een bewaker loopt heen en weer door het museum.

**Waarom:** Een bewaker die **rondloopt** heet: hij is **op patrouille**. Zo let hij op het hele museum.

## Een bewaker

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **bewaker**. Klik op **Player** en kies **Enemy** (vijand).

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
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

## Teken de bewaker

Klik op het **grijze vakje** in het bewaker-blok. Teken een bewaker met een **pet**, en klik op **Klaar**. 👮

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
```

## In het midden

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bewaker**. Typ **80** bij x en **40** bij y.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
```

## Op ronde

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bewaker**. Typ **30** bij vx en **0** bij vy.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
```

**vy 0** betekent: niet omhoog of omlaag. De bewaker loopt alleen **opzij**.

## Omdraaien bij de muur

Sleep ``||sprites:stel mySprite in op botsen tegen muur AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bewaker**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
```

Nu **stuitert** de bewaker tegen de muur. Zo loopt hij steeds heen en weer. ↔️

## Probeer het

Loopt de bewaker **heen en weer**? Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Je kunt nog gewoon langs hem lopen. Hij doet niks!

## 🧩 Nu: betrapt! @showdialog

**Wat:** Je krijgt **3 levens**. Pakt de bewaker je, dan ben je er een kwijt en moet je terug naar de deur.

## Drie levens

Sleep ``||info:zet leven op 3||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
```

## Als de bewaker je pakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Au!

Sleep ``||info:verander leven met -1||`` **in** het nieuwe overlap-blok.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Terug naar het begin

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het leven-blok in het overlap-blok. Kies **held**. Typ **24** en **104**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
})
```

## De bewaker ook terug

Sleep nog een ``||sprites:verplaats mySprite naar x y||`` eronder. Sleep **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**. Typ **80** en **40**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
```

**otherSprite** is de bewaker die jou pakt. Hij gaat terug naar zijn ronde. Anders staat hij meteen weer naast je!

## 🧩 Nu: de schatkisten @showdialog

**Wat:** Loop je over een **dichte** schatkist, dan gaat hij **open** en krijg je een punt. Bij **3** punten win je.

## Op een schatkist

Sleep ``||scene:op sprite van type Player overlapt op location||`` uit ``||scene:Scène||`` naar een **lege plek**. Klik op het tegeltje en kies de **dichte schatkist**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
})
```

## Maak hem open

Sleep ``||scene:zet op kolom 0 rij 0||`` **in** het nieuwe blok. Sleep **location** uit de bovenkant van het blok op het ronde blokje met **kolom** en **rij**. Klik op het tegeltje en kies de **open schatkist**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
})
```

**location** (Engels voor **plek**) is de plek van de kist waar je op staat. Daar komt nu een **open** kist.

## Een punt

Sleep ``||info:verander score met 1||`` **onder** het tegel-blok.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
```

**Waarom geeft een open kist geen punt meer?** Het blok kijkt alleen naar **dichte** kisten. 🗝️

## Bij 3 punten

Sleep ``||info:op score 100||`` naar een **lege plek**. Typ **3**.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
})
```

## Gewonnen

Sleep ``||game:game over WIN||`` **in** het blok ``||info:op score 3||``.

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
```

## Jouw tekst als je wint

Klik met de **rechter muisknop** op het blok ``||game:gebruik bericht Helaas! voor VERLIES||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Klik op **VERLIES** zodat er **WIN** staat, en typ **Gewonnen!**

```blocks
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. ✏️

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Maak alle **3** kisten open. Dat is nog **te makkelijk**: de bewaker ziet je niet eens! 😴

## 💡 Wat is een toestand? @showdialog

Een bewaker doet steeds **één ding tegelijk**. Dat heet zijn **toestand**:

- 🚶 **patrouille**: hij loopt heen en weer.
- 🏃 **jagen**: hij rent jou achterna.

De computer onthoudt de toestand in een **variabele**. Daar zet je een **woord** in: ``"patrouille"`` of ``"jagen"``.

Elke **0,2 seconde** kijkt de bewaker rond:
- Is hij op **patrouille** en sta jij **dichtbij**? Dan gaat hij **jagen**.
- Is hij aan het **jagen** en ben jij **ver weg**? Dan gaat hij terug op **patrouille**.

## Een variabele voor de toestand

Klik op ``||variables:Variabelen||`` en maak een variabele: **toestand**. Sleep ``||variables:stel toestand in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Sleep het witte tekstblokje ``||text:" "||`` uit **Tekst** (onder **Geavanceerd**) op de **0**, en typ **patrouille**.

```blocks
let toestand: string = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
```

De bewaker begint dus op **patrouille**.

## Rondkijken

Sleep ``||game:bij spel update elke 500 ms||`` uit ``||game:Spel||`` naar een **lege plek**. Typ **200**.

```blocks
let toestand: string = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
})
```

## 💡 Hoe ver weg ben je? @showdialog

Om te weten of je **dichtbij** bent, rekent de computer de **afstand** uit. Je telt twee dingen op:

- hoe ver je **opzij** van de bewaker bent: het verschil in **x**,
- hoe ver je **boven of onder** hem bent: het verschil in **y**.

Is een verschil **min** (bijvoorbeeld **-20**)? Dan maakt ``||math:absolute waarde van||`` er **20** van. Een afstand is nooit min. 📏

## Een variabele voor de afstand

Maak een variabele: **afstand**. Sleep ``||variables:stel afstand in op 0||`` **in** het blok ``||game:bij spel update elke 200 ms||``.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = 0
})
```

## Het verschil opzij

Sleep ``||math:absolute waarde van 0||`` uit ``||math:Rekenen||`` op de **0** in het afstand-blok.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(0)
})
```

## Held min bewaker

Sleep ``||math:0 - 0||`` op de **0** in het absolute-waarde-blok. Zet ``||sprites:held x||`` op de **eerste** 0 en ``||sprites:bewaker x||`` op de **tweede** 0.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x)
})
```

Gebruik het blokje ``||sprites:mySprite x||`` uit ``||sprites:Sprites||``, en kies **held** of **bewaker**.

## Plus...

Sleep ``||math:0 + 0||`` op een **lege plek**. Sleep je **absolute waarde**-blok op de **eerste** 0. Sleep dan het **plus**-blok terug in ``||variables:stel afstand in op||``.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + 0
})
```

## ...het verschil omhoog

Klik met de **rechter muisknop** op het absolute-waarde-blok en kies **Dupliceren**. Zet de kopie op de **tweede** 0 van het plus-blok. Klik in de kopie twee keer op **x** en kies **y**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
})
```

Nu staat er: _afstand = verschil opzij + verschil omhoog_. 📏

## Als...

Sleep ``||logic:als waar dan||`` uit ``||logic:Logisch||`` **onder** het afstand-blok.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (true) {
    }
})
```

## ...en...

Sleep ``||logic:waar en waar||`` op het woord **waar** in het als-blok.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (true && true) {
    }
})
```

Met **en** moeten **twee** dingen tegelijk kloppen.

## Op patrouille?

Sleep ``||logic:" " = " "||`` op de **eerste** plek in het en-blok. Zet er ``||variables:toestand||`` in, en typ **patrouille**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && true) {
    }
})
```

## Dichtbij?

Sleep ``||logic:0 < 0||`` op de **tweede** plek in het en-blok. Zet ``||variables:afstand||`` op de eerste 0, en typ **50**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
    }
})
```

**Wat staat er nu?** _Als de bewaker op patrouille is **en** de afstand kleiner is dan 50._ Beide moeten kloppen!

## Jagen!

Sleep ``||variables:stel toestand in op||`` **in** het als-blok. Typ **jagen**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
    }
})
```

## Uitroepteken

Sleep ``||sprites:mySprite zeg :)||`` **onder** het toestand-blok. Kies **bewaker** en typ **!**

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
    }
})
```

Nu zie je meteen: **hij heeft je gezien!** ❗

## Achter je aan

Sleep ``||sprites:zet myEnemy volg mySprite||`` eronder. Kies **bewaker** en **held**. Klik op het **plusje** en typ **45**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
})
```

**45** is net iets langzamer dan jij (60). Je kunt dus nog **ontsnappen**!

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Loop naar de bewaker toe. Krijgt hij een **!** en rent hij je achterna? Ren weg...

Hij blijft je **altijd** volgen. Hij geeft het nooit op! Dat los je nu op.

## Nog een als

Sleep nog een ``||logic:als waar dan||`` **onder** het eerste als-blok, nog **in** ``||game:bij spel update||``.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (true) {
    }
})
```

## Hetzelfde stukje

Klik met de **rechter muisknop** op het **en**-blok in het eerste als-blok en kies **Dupliceren**. Zet de kopie op **waar** in het nieuwe als-blok.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "patrouille" && afstand < 50) {
    }
})
```

## Aan het jagen?

Typ in de kopie **jagen** in plaats van **patrouille**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "jagen" && afstand < 50) {
    }
})
```

## Ver weg?

Klik in de kopie op **<** en kies **>**. Typ **90** in plaats van **50**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "jagen" && afstand > 90) {
    }
})
```

**Wat staat er nu?** _Als de bewaker aan het jagen is **en** de afstand groter is dan 90._

## Terug op patrouille

Sleep ``||variables:stel toestand in op||`` **in** het tweede als-blok. Typ **patrouille**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "jagen" && afstand > 90) {
        toestand = "patrouille"
    }
})
```

## Vraagteken

Sleep ``||sprites:mySprite zeg :)||`` eronder. Kies **bewaker** en typ **?**

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "jagen" && afstand > 90) {
        toestand = "patrouille"
        bewaker.sayText("?")
    }
})
```

Waar is die dief nou gebleven? ❓

## Stop met volgen

Sleep ``||sprites:set myEnemy unfollow||`` uit ``||sprites:Sprites||`` eronder. Kies **bewaker**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "jagen" && afstand > 90) {
        toestand = "patrouille"
        bewaker.sayText("?")
        bewaker.unfollow()
    }
})
```

**unfollow** is Engels voor **niet meer volgen**. Dit blok is (nog) niet vertaald.

## Weer op ronde

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` eronder. Kies **bewaker**, typ **30** en **0**.

```blocks
let toestand: string = null
let afstand: number = null
tiles.setCurrentTilemap(tilemap`museum`)
let held = sprites.create(img`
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
held.setPosition(24, 104)
controller.moveSprite(held, 60, 60)
let bewaker = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 8 8 5 5 8 8 8 8 f . .
    . . f f f f f f f f f f f f . .
    . . . f d d d d d d d d f . . .
    . . . f d f d d d d f d f . . .
    . . . f d d d d d d d d f . . .
    . . . . f d d 2 2 d d f . . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . f 8 8 8 5 8 8 8 8 8 8 f . .
    . . f d 8 8 8 8 8 8 8 8 d f . .
    . . f f f f 8 8 8 8 f f f f . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f f f f f . . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Enemy)
bewaker.setPosition(80, 40)
bewaker.setVelocity(30, 0)
bewaker.setBounceOnWall(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
toestand = "patrouille"
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    held.setPosition(24, 104)
    otherSprite.setPosition(80, 40)
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.chestClosed, function (sprite, location) {
    tiles.setTileAt(location, sprites.dungeon.chestOpen)
    info.changeScoreBy(1)
})
info.onScore(3, function () {
    game.gameOver(true)
})
game.onUpdateInterval(200, function () {
    afstand = Math.abs(held.x - bewaker.x) + Math.abs(held.y - bewaker.y)
    if (toestand == "patrouille" && afstand < 50) {
        toestand = "jagen"
        bewaker.sayText("!")
        bewaker.follow(held, 45)
    }
    if (toestand == "jagen" && afstand > 90) {
        toestand = "patrouille"
        bewaker.sayText("?")
        bewaker.unfollow()
        bewaker.setVelocity(30, 0)
    }
})
```

Nu loopt de bewaker weer **heen en weer**, net als aan het begin.

## Speel!

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Open de **3 schatkisten**. Kijk goed naar de bewaker: zegt hij **!**, ren dan weg! Zegt hij **?**, dan ben je veilig. 🤫

**Tip:** wacht achter een muurtje tot de bewaker voorbij is.

## Klaar! @showdialog

Knap! Je bewaker heeft nu **twee toestanden**: patrouille en jagen. Hij kiest zelf, met een **afstand** en twee **als**-blokken. Zo werken de vijanden in echte spellen ook! 🌟

🔑 **Geheime code: NACHTWAKER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de bewaker **scherper**: zet de **50** op **70**. Wordt het moeilijker?
2. Laat de bewaker tijdens het jagen **sneller** worden dan jij. Kun je dan nog winnen?
3. Bedenk een **derde** toestand, bijvoorbeeld **zoeken**: even stilstaan voordat hij teruggaat op patrouille.

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "museum": {
        "id": "museum",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAwYTAwMDgwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwNDAyMDQwNDA0MDQwNDAyMDEwMTA0MDQwNDA0MDQwNDA0MDQwMTAxMDQwNDA0MDQwNDA0MDQwNDAxMDEwNDAxMDEwNDA0MDEwMTA0MDEwMTA0MDQwNDA0MDQwNDA0MDQwMTAxMDQwNDA0MDQwNDA0MDIwNDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEyMjIyMjIyMjIyMDIwMDAwMDAyMDAyMDAwMDAwMjAwMjAwMDAwMDIwMDIyMjAwMjIyMDAyMDAwMDAwMjAwMjAwMDAwMDIwMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.chestClosed",
            "sprites.dungeon.chestOpen",
            "sprites.dungeon.floorLight2"
        ],
        "displayName": "museum"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
