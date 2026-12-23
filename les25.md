# Les 25: Pong voor twee

## Welkom! @showdialog

Hoi! Vandaag maak je **Pong**: tafeltennis op de computer. 🏓

Dit spel speel je met z'n **tweeën**, op **één toetsenbord**! Links staat het **rode** batje van speler 1, rechts het **blauwe** batje van speler 2.

Komt de bal langs het batje van je tegenstander? Dan krijg jij een **punt**. Wie het eerst **5 punten** heeft, wint! 🏆

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 💡 Twee spelers, één toetsenbord @showdialog

Het toetsenbord is in **twee helften** verdeeld. ⌨️

- **Speler 1** speelt **links** op het toetsenbord. **W** is omhoog en **S** is omlaag. De pijltjes werken ook.
- **Speler 2** speelt **rechts** op het toetsenbord. **I** is omhoog en **K** is omlaag.

Zo kunnen jullie naast elkaar zitten en tegelijk spelen.

Naast de spelcomputer zie je straks twee **poppetjes**: **rood** is speler 1, **blauw** is speler 2. Daarom krijgt speler 1 in dit spel de kleur rood.

De knoppen van de spelcomputer op het scherm zijn alleen voor **speler 1**.

## 🧩 Nu: het batje van speler 1 @showdialog

**Wat:** Een rood batje links, dat **op en neer** gaat.

**Waarom:** Met dit batje slaat speler 1 de bal terug.

## Het linker batje

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** ``||loops:bij opstarten||``. Klik op het pijltje bij **mySprite**, kies **Nieuwe variabele...** en typ **links**.

```blocks
let links = sprites.create(img`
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

## Teken een rood batje

Klik op het **grijze vakje**. Teken een **smal en hoog** rood batje, en klik op **Klaar**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
```

**Tip:** maak het batje **4 pixels breed** en **16 pixels hoog**.

## Helemaal links

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies **links**. Typ **8** bij x en **60** bij y.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
```

**x 8** is bijna tegen de **linkerrand**. **y 60** is midden in de hoogte.

## Op en neer

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **links**. Klik op het **plusje**. Typ bij **vx** een **0**, en laat **vy** op **100** staan.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
```

Met **vx 0** kan het batje **niet opzij**. Alleen **op en neer**. ↕️

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **links**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
```

## Probeer het

**Let op:** klik eerst één keer **op het scherm** van de spelcomputer. Dan luistert hij naar je toetsenbord.

Druk op **W** en **S**. Gaat het rode batje op en neer? 🟥

## 🧩 Nu: het batje van speler 2 @showdialog

**Wat:** Een blauw batje rechts, voor **speler 2**.

**Waarom:** Pong speel je samen!

Het blauwe batje krijgt een **andere soort**: **Enemy**. Dat betekent niet dat het een vijand is. De soort is een **etiket**. Zo weet de computer straks **welk** batje de bal raakt.

## Het rechter batje

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een nieuwe variabele **rechts**. Klik op **Player** en kies **Enemy**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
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

## Teken een blauw batje

Klik op het **grijze vakje** van **rechts**. Teken een blauw batje, en klik op **Klaar**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
```

## Helemaal rechts

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **rechts**. Typ **152** bij x en **60** bij y.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
```

Het scherm is **160** breed. **x 152** is dus bijna tegen de **rechterrand**.

## Speler 2 bestuurt

Klik op ``||controller:Controller||``. Sleep ``||controller:speler 2 verplaatst mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **rechts**. Klik op het **plusje**. Typ bij **vx** een **0**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
```

Dit blok luistert naar de toetsen van **speler 2**: **I** is omhoog en **K** is omlaag.

## Ook in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **rechts**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
```

## Probeer het

Druk op **I** en **K**. Gaat het blauwe batje op en neer? En het rode nog steeds met **W** en **S**? 🟥🟦

## 🧩 Nu: de bal @showdialog

**Wat:** Een bal die schuin wegvliegt en tegen de **randen** stuitert.

**Waarom:** Zonder bal geen Pong!

## Een bal

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een nieuwe variabele **bal**. Kies bij **Player** de soort **Projectile**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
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
    `, SpriteKind.Projectile)
```

## Teken de bal

Klik op het **grijze vakje** van **bal**. Teken een klein wit balletje, en klik op **Klaar**. ⚪

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
```

**Tip:** een bal van **4 bij 4** pixels is groot genoeg.

## Schuin weg

Sleep ``||sprites:stel snelheid mySprite in op vx 50 vy 50||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bal**. Typ **60** bij vx en **40** bij vy.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
```

**vx 60** is naar **rechts**, **vy 40** is naar **beneden**. Samen gaat de bal **schuin**. ↘️

## Stuiteren

Sleep ``||sprites:stel mySprite in op botsen tegen muur AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **bal**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
```

Raakt de bal de **rand** van het scherm, dan **stuitert** hij terug. Net als een echte bal.

## Probeer het

Stuitert de bal door het scherm? Hij gaat nog **dwars door** de batjes heen. Dat lossen we op! 🏓

## 🧩 Nu: terugslaan @showdialog

**Wat:** Raakt de bal een batje, dan vliegt hij **terug** naar de andere kant.

**Waarom:** Dat is wat een batje doet!

- Raakt hij het **rode** batje (Player)? Dan moet hij naar **rechts**: vx **80**.
- Raakt hij het **blauwe** batje (Enemy)? Dan moet hij naar **links**: vx **-80**.

80 is meer dan 60. Na het terugslaan gaat de bal dus **sneller**! 💨

## Als rood de bal raakt

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

## Naar rechts

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het overlap-blok. Kies **bal**. Klik op **x** en kies **vx (snelheid x)**. Typ **80**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
```

## Als blauw de bal raakt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **eerste** pijltje **Enemy** en bij het **tweede** **Projectile**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

## Naar links

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het nieuwe overlap-blok. Kies **bal** en **vx (snelheid x)**. Typ **-80**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
```

Met een **min** ervoor gaat de bal naar **links**.

## Probeer het

Speel samen! Slaan de batjes de bal **terug**? 🏓

## 🧩 Nu: punten @showdialog

**Wat:** Komt de bal **achter** een batje, dan krijgt de **ander** een punt. De bal begint dan weer in het **midden**.

**Waarom:** Zo zie je wie er wint!

De computer moet daarvoor **de hele tijd** kijken waar de bal is. Is **x kleiner dan 5**? Dan is de bal langs het rode batje, tegen de linkerrand.

## De hele tijd kijken

Klik op ``||game:Spel||``. Sleep ``||game:op spel update||`` naar een **lege plek**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
})
```

Wat hierin staat, doet de computer **steeds opnieuw**: wel **30 keer per seconde**!

## Een vraag

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan||`` **in** ``||game:op spel update||``.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (true) {
    }
})
```

## Kleiner dan

Sleep ``||logic:0 < 0||`` uit ``||logic:Logisch||`` op het woord **waar**. Typ **5** in het **tweede** vakje.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (0 < 5) {
    }
})
```

Het teken **<** betekent **kleiner dan**. Het smalle puntje wijst naar het kleinste getal.

## Waar is de bal?

Sleep ``||sprites:mySprite x||`` uit ``||sprites:Sprites||`` op de **eerste 0**. Kies **bal**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
    }
})
```

Nu staat er: _als bal x < 5_. Dus: **als de bal helemaal links is**.

## Een punt voor speler 2

Klik op ``||info:Info||``. Sleep ``||info:verander speler 2 score met 1||`` **in** het **als**-blok.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
    }
})
```

De bal is langs **rood**. Dus **speler 2** (blauw) krijgt een punt! Je ziet de score van speler 2 rechtsboven.

## Terug naar het midden

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het score-blok, nog **in** het **als**-blok. Kies **bal**. Typ **80** en **60**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
    }
})
```

**Waarom?** Anders blijft de bal tegen de rand hangen, en krijgt speler 2 steeds weer een punt.

## Omhoog of omlaag

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het verplaats-blok, nog **in** het **als**-blok. Kies **bal** en **vy (snelheid y)**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = 0
    }
})
```

**vy** is hoe snel de bal **omhoog** of **omlaag** gaat.

## Willekeurig

Klik op ``||math:Rekenen||``. Sleep ``||math:kies willekeurig 0 tot 10||`` op de **0** bij **vy**. Typ **-60** en **60**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
```

**Willekeurig** betekent: de computer kiest **zelf** een getal, elke keer een ander. Net als een **dobbelsteen**. 🎲 Zo gaat de bal na een punt soms omhoog, soms omlaag en soms bijna recht. Een batje dat **stil** blijft staan, vangt hem dan niet meer vanzelf.

## Een kopie

Klik met de **rechter muisknop** op het **als**-blok en kies **Dupliceren**. Zet de kopie **onder** het eerste **als**-blok, ook in ``||game:op spel update||``.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
```

## Helemaal rechts

Klik in de **kopie** op **<** en kies **>**. Typ **155** in plaats van **5**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
```

**>** betekent **groter dan**. Is **bal x** groter dan 155, dan is de bal langs het **blauwe** batje.

## Een punt voor speler 1

Klik in de **kopie** op **speler 2** en kies **speler 1**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player1.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
```

De bal is langs **blauw**. Dus nu krijgt **speler 1** (rood) het punt. Die score staat linksboven.

## Probeer het

Speel samen. Krijg je een **punt** als de bal langs je tegenstander gaat? Begint de bal dan weer in het **midden**, en gaat hij elke keer een **andere kant** op? 🏓

## 🧩 Nu: wie wint? @showdialog

**Wat:** Wie het eerst **5 punten** heeft, wint.

**Waarom:** Dan is er na een paar minuten een **winnaar**. Tijd voor een nieuwe ronde! 🏆

## Speler 1 heeft 5

Klik op ``||info:Info||``. Sleep ``||info:op speler 2 score 100||`` naar een **lege plek**. Kies **speler 1** en typ **5**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player1.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
info.player1.onScore(5, function () {
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **in** het nieuwe blok. Klik op **GAME OVER!** en typ **Speler 1 wint!**

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player1.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
info.player1.onScore(5, function () {
    game.setGameOverMessage(true, "Speler 1 wint!")
})
```

Zonder dit blok zegt het spel **YOU WIN!** in het Engels. Maar wie wint er dan? Nu staat het er precies. ✏️

## Game over

Sleep ``||game:game over WIN||`` **onder** het bericht-blok.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player1.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
info.player1.onScore(5, function () {
    game.setGameOverMessage(true, "Speler 1 wint!")
    game.gameOver(true)
})
```

Onder je tekst staan straks de punten: **P1** is speler 1 en **P2** is speler 2. **New Best Score!** is Engels voor: nieuwe beste score. Die woorden kun je niet veranderen.

## En voor speler 2

Klik met de **rechter muisknop** op het blok ``||info:op speler 1 score 5||`` en kies **Dupliceren**. Klik in de kopie op **speler 1** en kies **speler 2**.

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player1.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
info.player1.onScore(5, function () {
    game.setGameOverMessage(true, "Speler 1 wint!")
    game.gameOver(true)
})
info.player2.onScore(5, function () {
    game.setGameOverMessage(true, "Speler 1 wint!")
    game.gameOver(true)
})
```

## Speler 2 wint

Klik in de **kopie** op **Speler 1 wint!** en typ **Speler 2 wint!**

```blocks
let links = sprites.create(img`
    2 2 2 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 3 3 2
    2 2 2 2
    `, SpriteKind.Player)
links.setPosition(8, 60)
controller.moveSprite(links, 0, 100)
links.setStayInScreen(true)
let rechts = sprites.create(img`
    8 8 8 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 9 9 8
    8 8 8 8
    `, SpriteKind.Enemy)
rechts.setPosition(152, 60)
controller.player2.moveSprite(rechts, 0, 100)
rechts.setStayInScreen(true)
let bal = sprites.create(img`
    . 1 1 .
    1 1 1 1
    1 1 1 1
    . 1 1 .
    `, SpriteKind.Projectile)
bal.setVelocity(60, 40)
bal.setBounceOnWall(true)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = 80
})
sprites.onOverlap(SpriteKind.Enemy, SpriteKind.Projectile, function (sprite, otherSprite) {
    bal.vx = -80
})
game.onUpdate(function () {
    if (bal.x < 5) {
        info.player2.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
    if (bal.x > 155) {
        info.player1.changeScoreBy(1)
        bal.setPosition(80, 60)
        bal.vy = randint(-60, 60)
    }
})
info.player1.onScore(5, function () {
    game.setGameOverMessage(true, "Speler 1 wint!")
    game.gameOver(true)
})
info.player2.onScore(5, function () {
    game.setGameOverMessage(true, "Speler 2 wint!")
    game.gameOver(true)
})
```

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. **Let op:** klik eerst één keer **op het scherm** van de spelcomputer. Dan luistert hij naar je toetsenbord.

- Speler 1 (rood, links): **W** is omhoog en **S** is omlaag.
- Speler 2 (blauw, rechts): **I** is omhoog en **K** is omlaag.

Wie haalt als eerste **5 punten**? 🏓🏆

## Klaar! @showdialog

Gaaf! Je hebt een spel voor **twee spelers** gemaakt. Je weet nu hoe je **speler 2** laat besturen, en hoe je met **<** en **>** kijkt waar iets is. 🌟

🔑 **Geheime code: PINGPONG**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Speel een **geluid** als een batje de bal raakt. Kijk bij ``||music:Muziek||``.
2. Maak de batjes **langer** of **korter**. Wat is het leukst?
3. Laat de bal bij het terugslaan ook een **willekeurige** kant op gaan: zet in de overlap-blokken ook **vy** op ``||math:kies willekeurig -60 tot 60||``.
