# Les 29: Slimme zombies

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. Je hebt de makkelijkere lessen al gedaan. Knap! 💪

Vandaag maak je **Zombiekamer**. Je pakt munten in een kamer met een grote muur in het midden. 🧟

Een zombie zit je achterna. Eerst is hij **dom**: hij loopt zo tegen de muur. Daarna maak je hem **slim**: hij gaat je **voetstappen** achterna, net als een speurhond. 🐕

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de kamer en je held @showdialog

**Wat:** Je zet een kamer neer en een held die je met de pijltjes bestuurt.

**Waarom:** Eerst moet er een plek zijn om rond te rennen.

## De kamer

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **in** ``||loops:bij opstarten||``. Klik op het **grijze vakje**, klik bovenaan op **Mijn materialen** en kies **kamer**. Klik op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
```

De kamer heeft muren van **bakstenen** en een groot blok in het midden. Daar kun je omheen rennen. 🧱

## Je held

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het tegelkaart-blok. Klik op **mySprite**, kies **Nieuwe variabele...** en typ **held**.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
let held = sprites.create(img`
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

## Teken je held

Klik op het **grijze vakje** in het held-blok. Teken je held, of kies er een bij **Gallerij**. Klik op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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

**Tip:** maak je held niet groter dan het vakje. Dan past hij makkelijk tussen de muren.

## Linksboven beginnen

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Typ **24** bij x en **24** bij y.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
```

**Waarom 24?** Een tegel is **16** puntjes. Op **24** sta je midden op de tweede tegel, net naast de muur.

## Lopen

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Klik op het **plusje** en typ **70** bij vx en **70** bij vy.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
```

De muren houden je vanzelf tegen. Muren zijn de tegels die je in de kaart **muur** hebt gemaakt.

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Kun je rondjes rennen om het blok in het midden?

## 🧩 Nu: een domme zombie @showdialog

**Wat:** Een zombie loopt **recht op je af**.

**Waarom:** Zo zie je straks wat er **mis** gaat met recht op je af lopen. Dat maak je daarna slim.

## Een zombie

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **zombie**. Klik op **Player** en kies **Enemy** (Engels voor **vijand**).

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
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

## Teken een zombie

Klik op het **grijze vakje** in het zombie-blok. Teken een groene zombie, en klik op **Klaar**. 🧟

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
```

## Rechtsonder

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **zombie**. Typ **136** bij x en **104** bij y.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
```

Nu begint de zombie in de **andere hoek**, zo ver mogelijk van jou.

## Kom hier!

Sleep ``||sprites:zet myEnemy volg mySprite||`` **onderaan** in ``||loops:bij opstarten||``. Kies **zombie** en **held**. Klik op het **plusje** en typ **50** bij snelheid.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
```

**Wat doet dit blokje?** De zombie loopt steeds **recht** naar jou toe.

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Ga aan de **andere kant** van het blok in het midden staan.

Wat doet de zombie? Hij loopt **tegen de muur** en blijft daar hangen. Zo dom! Hij weet niet dat hij **om** de muur heen moet. 🤔

## 🧩 Nu: levens @showdialog

**Wat:** Je krijgt **3 levens**. Pakt de zombie je, dan ben je er een kwijt.

**Waarom:** Anders is de zombie niet eng!

## Drie levens

Klik op ``||info:Info||``. Sleep ``||info:zet leven op 3||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
```

Linksboven zie je nu **3 hartjes**. ❤️

## Als de zombie je pakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Au!

Sleep ``||info:verander leven met -1||`` **in** het nieuwe overlap-blok.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
})
```

Heb je **0** levens? Dan is het spel afgelopen. Dat doet de computer vanzelf.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Terug naar de hoek

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het leven-blok. Sleep **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**. Typ **136** en **104**.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
})
```

**otherSprite** is de **zombie** die jou pakt. Hij gaat terug naar zijn hoek. Anders pakt hij je meteen nog een keer!

## Schudden

Klik op ``||scene:Scène||``. Sleep ``||scene:cameratrilling met 4 pixels voor 500 ms||`` **onderaan** in het overlap-blok.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
```

Nu **schudt** het scherm als je geraakt wordt. Dan voel je het echt. 💥

## 💡 Slim zoeken: voetstappen @showdialog

Hoe vindt een **speurhond** iemand? Hij **ruikt** de voetstappen, en loopt ze één voor één achterna. 🐕

Waar jij hebt gelopen, kan geen muur staan. Want daar liep jij! Dus als de zombie **jouw voetstappen** volgt, loopt hij **vanzelf om de muur heen**.

Dat ga je nu bouwen:
1. Elke **0,3 seconde** zet je een voetstap neer.
2. De zombie loopt naar de **oudste** voetstap.
3. Is hij daar, dan **verdwijnt** die voetstap. Dan is de volgende de oudste.

## Steeds opnieuw

Sleep ``||game:bij spel update elke 500 ms||`` uit ``||game:Spel||`` naar een **lege plek**. Typ **300**.

```blocks
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
})
```

**300 ms** is ongeveer een **derde** van een seconde.

## Een voetstap

Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** het blok ``||game:bij spel update||``. Maak een **nieuwe variabele**: **voetstap**.

```blocks
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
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
})
```

## Teken een voetstap

Klik op het **grijze vakje** in het voetstap-blok. Teken een **klein grijs voetje**. Klik op **Klaar**. 👣

```blocks
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Player)
})
```

**Tip:** maak hem klein, linksboven in het vakje. Een grote voetstap staat in de weg.

## Een nieuwe soort

Klik op **Player** in het voetstap-blok en kies **Voeg een nieuwe kind toe...** (kind betekent hier **soort**). Typ **Voetstap** en bevestig.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
})
```

**Waarom een eigen soort?** Een voetstap is geen speler en geen vijand. Zo kan de computer ze straks **apart** vinden.

## Waar jij staat

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het voetstap-blok. Kies **voetstap**. Sleep ``||sprites:mySprite x||`` op de **0** bij x en kies **held**. Doe hetzelfde bij y: ``||sprites:held y||``.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
zombie.follow(held, 50)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
})
```

Klik bij het tweede blokje op **x** en kies **y**. Nu komt de voetstap precies **waar jij staat**.

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Zie je een spoor van **voetstappen** achter je? 👣 De zombie doet er nog niks mee.

## 💡 Een lus voor alle zombies @showdialog

Straks komen er **meer** zombies. Die moeten allemaal je spoor volgen.

Het blok ``||loops:voor element waarde van lijst||`` doet dat. Het pakt de zombies **één voor één**, en doet bij elke zombie wat erin staat. Zo'n blok heet een **lus**. 🔁

**Eerst** haal je het domme volg-blok weg. De lus doet het straks beter.

## Weg met dom volgen

Sleep het blok ``||sprites:zet zombie volg held||`` uit ``||loops:bij opstarten||`` naar de **prullenbak** (de gereedschapskist links).

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
})
```

Nu staat de zombie stil. Dat is even goed zo.

## Een lus

Klik op ``||loops:Lussen||``. Sleep ``||loops:voor element waarde van lijst||`` **onderaan** in het blok ``||game:bij spel update||``. Sleep ``||sprites:lijst van sprites van type Player||`` uit ``||sprites:Sprites||`` op **lijst**, en kies **Enemy**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
    }
})
```

Klik op **waarde** en kies **Nieuwe variabele...** Typ **vijand**. Dat is steeds de zombie waar de lus op dat moment mee bezig is.

## Elke zombie volgt

Sleep ``||sprites:zet myEnemy volg mySprite||`` **in** de lus. Kies **vijand** en **held**. Klik op het **plusje** en typ **50**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(held, 50)
    }
})
```

Dit is nog steeds **dom** volgen. Nu maak je er **voetstappen** van.

## De oudste voetstap

Klik op ``||arrays:Matrices||`` (onder **Geavanceerd**). Sleep ``||arrays:lijst haal waarde op, op 0||`` op **held** in het volg-blok. Sleep ``||sprites:lijst van sprites van type Player||`` op **lijst**, en kies **Voetstap**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
```

**Wat staat er nu?** _Volg voetstap nummer 0._ De computer telt vanaf **0**. Nummer 0 is de **eerste** in de lijst, en dat is de **oudste** voetstap.

## Zombie bij een voetstap

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies **Enemy** en **Voetstap**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
})
```

## Opeten!

Sleep ``||sprites:vernietig mySprite||`` **in** het nieuwe overlap-blok. Sleep **otherSprite** uit de bovenkant van het blok op **mySprite**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

Raakt een zombie een voetstap, dan is die **weg**. Dan is de volgende voetstap de oudste.

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Ren om het blok in het midden heen.

Loopt de zombie nu over je **spoor**, en dus **om de muur heen**? Hij snuffelt je achterna! 🐕 Wordt hij gepakt door een hartje minder?

## 🧩 Nu: munten en winnen @showdialog

**Wat:** Er ligt een **munt** in de kamer. Pak je hem, dan krijg je een punt en ligt hij ergens anders. Bij **10** punten win je.

**Waarom:** Nu moet je wel door de kamer rennen, met de zombie op je hielen!

## Een munt

Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **munt**. Kies bij **Player** de soort **Food**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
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
    `, SpriteKind.Food)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Teken een munt

Klik op het **grijze vakje** in het munt-blok. Teken een gele munt, en klik op **Klaar**. 🪙

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Op een vloertegel

Sleep ``||scene:plaats mySprite bovenop willekeurige||`` uit ``||scene:Scène||`` **onderaan** in ``||loops:bij opstarten||``. Kies **munt**. Klik op het tegeltje en kies de **grijze vloertegel**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

Nu ligt de munt op een **willekeurige vloertegel**. Nooit in een muur!

## Munt gepakt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het tweede pijltje **Food**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

## Een punt

Sleep ``||info:verander score met 1||`` **in** het nieuwe overlap-blok.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
})
```

## Een nieuwe plek

Sleep ``||scene:plaats mySprite bovenop willekeurige||`` **onder** het score-blok. Sleep **otherSprite** op **mySprite**, en kies weer de **vloertegel**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(otherSprite, sprites.dungeon.floorLight2)
})
```

**otherSprite** is de munt die je pakt. Die springt naar een andere plek.

## Bij 10 punten

Sleep ``||info:op score 100||`` uit ``||info:Info||`` naar een **lege plek**. Typ **10**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(otherSprite, sprites.dungeon.floorLight2)
})
info.onScore(10, function () {
})
```

## Gewonnen

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **in** het blok ``||info:op score 10||``.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(otherSprite, sprites.dungeon.floorLight2)
})
info.onScore(10, function () {
    game.gameOver(true)
})
```

## Jouw tekst als je wint

Klik met de **rechter muisknop** op het blok ``||game:gebruik bericht Helaas! voor VERLIES||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Klik op **VERLIES** zodat er **WIN** staat, en typ **Gewonnen!**

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
game.setGameOverMessage(true, "Gewonnen!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(otherSprite, sprites.dungeon.floorLight2)
})
info.onScore(10, function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. ✏️

## 🧩 Nu: nog een zombie @showdialog

**Wat:** Er komt een **tweede** zombie bij.

**Waarom:** Je lus doet het werk al voor **alle** zombies. Je hoeft hem dus **niks** te leren!

## Zombie nummer twee

Klik met de **rechter muisknop** op het blok ``||variables:stel zombie in op||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **zombie2**.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
game.setGameOverMessage(true, "Gewonnen!")
let zombie2 = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(otherSprite, sprites.dungeon.floorLight2)
})
info.onScore(10, function () {
    game.gameOver(true)
})
```

## Rechtsboven

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **zombie2**. Typ **136** bij x en **24** bij y.

```blocks
namespace SpriteKind {
    export const Voetstap = SpriteKind.create()
}
let voetstap: Sprite = null
tiles.setCurrentTilemap(tilemap`kamer`)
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
held.setPosition(24, 24)
controller.moveSprite(held, 70, 70)
let zombie = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie.setPosition(136, 104)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
let munt = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
tiles.placeOnRandomTile(munt, sprites.dungeon.floorLight2)
game.setGameOverMessage(true, "Gewonnen!")
let zombie2 = sprites.create(img`
    . . . . f f f f f f f f . . . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 f 1 f 7 7 f 1 f 7 f . .
    . . f 7 f f 1 7 7 f f 1 7 f . .
    . . f 7 7 7 7 7 7 7 7 7 7 f . .
    . . f 7 7 f 2 f 2 f 2 f 7 f . .
    . . . f 7 7 7 7 7 7 7 7 f . . .
    . . f f 8 8 8 8 8 8 8 8 f f . .
    . f 7 f 8 8 f 8 8 f 8 8 f 7 f .
    . f 7 f 8 8 8 8 8 8 8 8 f 7 f .
    . . f f 8 8 8 8 f 8 8 8 f f . .
    . . . f b b b f f b b b f . . .
    . . . f b b f . . f b b f . . .
    . . . f 7 7 f . . f 7 7 f . . .
    . . . . f f . . . . f f . . . .
    `, SpriteKind.Enemy)
zombie2.setPosition(136, 24)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(136, 104)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(300, function () {
    voetstap = sprites.create(img`
        . b b . . .
        b b b b . .
        b b b b . .
        . b b . b b
        . . . b b b
        . . . b b .
        `, SpriteKind.Voetstap)
    voetstap.setPosition(held.x, held.y)
    for (let vijand of sprites.allOfKind(SpriteKind.Enemy)) {
        vijand.follow(sprites.allOfKind(SpriteKind.Voetstap)[0], 50)
    }
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Voetstap, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    tiles.placeOnRandomTile(otherSprite, sprites.dungeon.floorLight2)
})
info.onScore(10, function () {
    game.gameOver(true)
})
```

Zie je? Je hoeft de tweede zombie **niet** te leren hoe hij je volgt. De lus doet het al voor **elke** zombie. 🔁

## Speel!

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Pak **10 munten** voordat de zombies je drie keer pakken. 🧟🧟

**Tip:** ren in een **grote cirkel**. Dan lopen de zombies achter je aan, ver weg van de munt.

## Klaar! @showdialog

Knap! Je zombies volgen nu je **voetstappen**. Zo vinden ze de weg om muren heen. Echte spelmakers noemen dat **pad zoeken**. En met één **lus** werkt het voor **alle** zombies. 🌟

🔑 **Geheime code: SPEURNEUS**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de voetstappen **onzichtbaar**: zoek ``||sprites:stel mySprite in op onzichtbaar AAN||``. Wordt het spel enger?
2. Zet de **300** op **600**. Hoe slim zijn de zombies nu?
3. Maak een **derde** zombie, of teken je eigen kamer met meer muren.

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "kamer": {
        "id": "kamer",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAwYTAwMDgwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMjAyMDIwMjAyMDIwMjAyMDEwMTAyMDIwMjAyMDIwMjAyMDIwMTAxMDIwMjAxMDEwMTAxMDIwMjAxMDEwMjAyMDEwMTAxMDEwMjAyMDEwMTAyMDIwMjAyMDIwMjAyMDIwMTAxMDIwMjAyMDIwMjAyMDIwMjAxMDEwMTAxMDEwMTAxMDEwMTAxMDEyMjIyMjIyMjIyMDIwMDAwMDAyMDAyMDAwMDAwMjAwMjIwMjIwMjIwMDIyMDIyMDIyMDAyMDAwMDAwMjAwMjAwMDAwMDIwMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.floorLight2"
        ],
        "displayName": "kamer"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
