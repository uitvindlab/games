# Les 47: Rekenrace

## Welkom! @showdialog

Hoi! Vandaag maak je een **Rekenrace**. 🏎️

Je **raceauto** zegt een keersom, bijvoorbeeld **4 x 3**. Boven staan **twee borden** met een getal. Eén getal is het goede antwoord. Rijd naar het **goede bord**!

Goed? Dan krijg je een **punt**. Fout? Geeft niks: je ziet het goede antwoord, en je rijdt gewoon verder. Na **12 sommen** ben je bij de **finish**. 🏁

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een raceauto @showdialog

**Wat:** Je maakt een raceauto die je met de pijltjes bestuurt.

**Waarom:** Met de auto rijd je straks naar het goede antwoord.

## Gras

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Kies **groen**.

```blocks
scene.setBackgroundColor(7)
```

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het achtergrond-blok.

```blocks
scene.setBackgroundColor(7)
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

Een **sprite** (zeg: sprajt) is een plaatje in je spel dat kan bewegen.

## Teken een raceauto

Klik op het **grijze vakje** in het blok. Teken een **raceauto** van bovenaf, met de neus naar **boven**. Klik op **Klaar**. 🏎️

```blocks
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
```

## Rijden

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

## Blijf in het scherm

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
```

Druk op de **pijltjes** van je toetsenbord. Rijdt je auto?

## 🧩 Nu: jouw tafel @showdialog

**Wat:** Je kiest welke **tafel** je oefent. We beginnen met de tafel van **3**.

**Waarom:** Alle sommen in je spel komen uit die tafel.

## Een doosje voor de tafel

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **tafel**. Sleep ``||variables:stel tafel in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **3**.

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
```

Een **variabele** is een doosje met een naam erop. In het doosje **tafel** zit nu het getal **3**. 📦

## 🧩 Nu: twee borden @showdialog

**Wat:** Je zet **twee borden** boven in het scherm. Eén bord is **goed**, het andere bord is **fout**.

**Waarom:** Zo kun je kiezen. Je moet wel eerst **rekenen**!

## Het goede bord

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **goed**. Klik op **Player** en kies **Food**.

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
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
```

**Food** is het soort voor het **goede** bord. Zo weet de computer welk bord goed is.

## Teken een bord

Klik op het **grijze vakje** en teken een **bord** op een paal. Een **vraagteken** erop is leuk! Klik op **Klaar**. 🪧

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
```

Het getal komt straks in een **tekstwolkje** boven het bord.

## Links boven

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **goed**. Typ **30** bij x en **40** bij y.

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
```

## Het foute bord

Klik met de **rechter muisknop** op het blok ``||variables:stel goed in op||``. Kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **fout**. Klik op **Food** en kies **Enemy**.

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
```

**Dupliceren** kopieert het blok, met je tekening erin. **Enemy** (vijand) is het soort voor het **foute** bord.

## Rechts boven

Sleep nog een ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **fout**. Typ **130** bij x en **40** bij y.

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
```

## 🧩 Nu: een som @showdialog

**Wat:** De computer kiest een getal van 1 tot 10, en maakt er een keersom mee: bijvoorbeeld **4 x 3**. Het goede bord zegt het **antwoord**. Het foute bord zegt een **ander** getal.

**Waarom:** Dat is de rekenrace!

## 💡 Wat is een functie? @showdialog

Een **functie** is een rijtje blokken met een **naam**. 📜

Net als een recept: je schrijft het één keer op. Daarna zeg je alleen nog de naam, en dan gebeurt alles wat in het recept staat.

Jouw functie heet **nieuweSom**. Die maakt steeds een nieuwe som.

## Een functie

Klik op ``||advanced:Geavanceerd||`` en dan op ``||functions:Functies||``. Klik op **Maak een functie...** Typ **nieuweSom** en klik op **Klaar**.

```blocks
let tafel = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
}
```

## Een getal

Maak een variabele: **a**. Sleep ``||variables:stel a in op 0||`` **in** de functie. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **1** en **10**.

```blocks
let tafel = 0
let a = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
    a = randint(1, 10)
}
```

## Het antwoord

Maak een variabele: **antwoord**. Sleep ``||variables:stel antwoord in op 0||`` **onder** het blok van **a**. Zet op de **0** een ``||math:0 × 0||`` uit ``||math:Rekenen||``. Zet ``||variables:a||`` op de eerste 0, en ``||variables:tafel||`` op de tweede.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
}
```

De computer rekent het antwoord zelf uit: **a × tafel**. Is **a** bijvoorbeeld **4**, dan is het antwoord **4 × 3 = 12**. 🧮

## De som als tekst

Maak een variabele: **som**. Sleep ``||variables:stel som in op 0||`` **onder** het antwoord-blok. Klik op ``||advanced:Geavanceerd||`` en dan op ``||text:Tekst||``. Sleep ``||text:voeg samen||`` op de **0**. Klik op het **plusje**, zodat er **drie** vakjes zijn. Zet ``||variables:a||`` in het eerste vakje. Typ in het middelste vakje een **spatie**, een **x** en nog een **spatie**. Zet ``||variables:tafel||`` in het laatste vakje.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
}
```

**voeg samen** plakt stukjes aan elkaar: **4**, dan **x** met spaties eromheen, dan **3**. Samen: **4 x 3**.

## De auto zegt de som

Sleep ``||sprites:mySprite zeg :)||`` uit ``||sprites:Sprites||`` **onderaan** in de functie. Sleep ``||variables:som||`` op de **:)**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
}
```

## Het goede getal

Sleep nog een ``||sprites:mySprite zeg :)||`` **onderaan** in de functie. Kies **goed**. Sleep ``||variables:antwoord||`` op de **:)**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
}
```

## Het foute getal

Sleep nog een ``||sprites:mySprite zeg :)||`` **onderaan** in de functie. Kies **fout**. Zet op de **:)** een ``||math:0 + 0||``. Zet ``||variables:antwoord||`` op de eerste 0, en ``||variables:tafel||`` op de tweede.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    fout.sayText(antwoord + tafel)
}
```

**antwoord + tafel** is precies **één keer de tafel te veel**. Bij **4 x 3** zegt het foute bord dus **15**. Lijkt goed, maar is fout! 😉

## Roep de functie aan

Klik op ``||functions:Functies||``. Sleep ``||functions:aanroep nieuweSom||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    fout.sayText(antwoord + tafel)
}
```

**Aanroepen** betekent: _doe nu wat in de functie staat!_ Klik een paar keer op het **rondje met het pijltje**. Zegt je auto steeds een **andere som**? En klopt het goede bord?

## 🧩 Nu: links of rechts @showdialog

**Wat:** Het goede bord staat nu altijd **links**. Dat is wel erg makkelijk! De computer gaat elke som **kiezen**: staat het goede bord links of rechts?

**Waarom:** Dan moet je echt rekenen. 🧠

## Als dan anders

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan anders||`` in de functie, **onder** het zeg-blok van **goed** en **boven** het zeg-blok van **fout**. Sleep het zeg-blok van **fout** in het **dan**-deel.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (true) {
        fout.sayText(antwoord + tafel)
    } else {
    }
}
```

## Kop of munt

Sleep ``||logic:0 = 0||`` op het woord **waar**. Zet op de **eerste 0** een ``||math:kies willekeurig 0 tot 10||``. Typ **1** en **2**. Typ in de tweede 0 een **1**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        fout.sayText(antwoord + tafel)
    } else {
    }
}
```

De computer kiest **1** of **2**. Net als kop of munt: de helft van de keren is het **1**. 🪙

## Goed links

Sleep twee keer ``||sprites:stel mySprite x in op 0||`` **boven** het zeg-blok, in het **dan**-deel. Kies bij het eerste blok **goed** en typ **30**. Kies bij het tweede blok **fout** en typ **130**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
    }
}
```

## Goed rechts

Maak het **anders**-deel net zo: dupliceer de **drie** blokken uit het **dan**-deel één voor één, en zet de kopieën in het **anders**-deel. Verander daar **30** in **130**, en **130** in **30**. Klik in het laatste zeg-blok op de **+** en kies **-**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
```

Nu staat het goede bord de ene keer **links** en de andere keer **rechts**.

En het foute getal is de ene keer **één tafel meer**, en de andere keer **één tafel minder**. Bij **4 x 3** is dat **15** of **9**.

## Probeer het

Klik een paar keer op het **rondje met het pijltje**. Staat het goede bord nu soms rechts?

## 🧩 Nu: naar het goede bord rijden @showdialog

**Wat:** Rijd je naar het **goede** bord? Dan krijg je een **punt** en hoor je een geluid. Je auto gaat terug naar de start, en je krijgt een nieuwe som.

## Als je bij het goede bord bent

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Food**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

## Een punt

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` **in** het overlap-blok.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
})
```

## Ba ding!

Klik op ``||music:Muziek||``. Sleep ``||music:play sound ba ding in background||`` **onder** het score-blok.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
```

## Een nieuwe som

Sleep ``||functions:aanroep nieuweSom||`` uit ``||functions:Functies||`` **onderaan** in het overlap-blok.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
```

## Terug naar de start

Sleep ``||sprites:verplaats mySprite naar x y||`` **bovenaan** in de functie, **boven** het blok van **a**. Typ **80** bij x en **100** bij y.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
```

Elke nieuwe som begint je auto weer **onderaan**, in het midden. 🏎️

## 🧩 Nu: het foute bord @showdialog

**Wat:** Rijd je naar het **foute** bord? Geeft niks! Je ziet de som met het **goede antwoord**. Daarna krijg je gewoon een nieuwe som.

**Waarom:** Van een fout leer je juist veel. Zo onthoud je het de volgende keer. 💪

## Als je bij het foute bord bent

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Geeft niks!

Klik op ``||game:Spel||``. Sleep ``||game:splash||`` **in** het nieuwe overlap-blok. Typ **Geeft niks!** Klik op het **plusje**. Zet in het tweede vakje een ``||text:voeg samen||`` met **drie** vakjes: ``||variables:som||``, dan een **spatie**, een **=** en een **spatie**, en dan ``||variables:antwoord||``.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    game.splash("Geeft niks!", som + " = " + antwoord)
})
```

**splash** is Engels voor een **groot bord** met tekst. Er staat bijvoorbeeld: **Geeft niks! 4 x 3 = 12**. Het bord blijft staan tot je op **A** drukt (de **spatiebalk**).

## Verder racen

Sleep ``||functions:aanroep nieuweSom||`` **onder** het splash-blok.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    game.splash("Geeft niks!", som + " = " + antwoord)
    nieuweSom()
})
```

## Probeer het

Rijd naar het **goede** bord. Hoor je **ba ding**? Rijd daarna eens naar het **foute** bord. Zie je het goede antwoord?

## 🧩 Nu: de finish @showdialog

**Wat:** Na **12 sommen** ben je bij de **finish**. Dan stopt het spel, en zie je hoeveel punten je hebt.

**Waarom:** Een race heeft altijd een finish! 🏁

## Sommen tellen

Maak een variabele: **sommen**. Sleep ``||variables:verander sommen met 1||`` **bovenaan** in de functie.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
let sommen = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    sommen += 1
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    game.splash("Geeft niks!", som + " = " + antwoord)
    nieuweSom()
})
```

Elke keer dat de functie een nieuwe som maakt, komt er **1** bij. Zo telt de computer de sommen.

## De finish

Sleep ``||logic:als waar dan||`` **bovenaan** in de functie, **boven** het blok ``||variables:verander sommen met 1||``. Zet er ``||logic:0 = 0||`` op met ``||variables:sommen||`` = **12**. Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` in het **als**-blok.

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
let sommen = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
function nieuweSom () {
    if (sommen == 12) {
        game.gameOver(true)
    }
    sommen += 1
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    game.splash("Geeft niks!", som + " = " + antwoord)
    nieuweSom()
})
```

**Wat staat er?** _Als je al 12 sommen hebt gehad, dan ben je bij de finish._ Anders komt er een nieuwe som bij.

## Jouw eigen tekst

Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` uit ``||game:Spel||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Finish!**

```blocks
let tafel = 0
let a = 0
let antwoord = 0
let som = ""
let sommen = 0
scene.setBackgroundColor(7)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . 5 5 . . . . . . . .
    . . . f f f f f f f f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f 2 2 2 2 2 2 f . . . . .
    . . . . 2 2 2 2 2 2 . . . . . .
    . . . . 2 2 f f 2 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . . 2 f 9 9 f 2 . . . . . .
    . . . f 2 2 f f 2 2 f . . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . f f 2 2 2 2 2 2 f f . . . .
    . . . f f 2 2 2 2 f f . . . . .
    . . . . . f f f f . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
tafel = 3
let goed = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Food)
goed.setPosition(30, 40)
let fout = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . f f f f f f f f f f f f f f .
    . f 1 1 1 1 1 8 8 8 1 1 1 1 f .
    . f 1 1 1 1 8 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 8 1 1 1 f .
    . f 1 1 1 1 1 1 1 8 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 1 1 1 1 8 1 1 1 1 1 f .
    . f f f f f f f f f f f f f f .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . . e e . . . . . . .
    . . . . . . e e e e . . . . . .
    `, SpriteKind.Enemy)
fout.setPosition(130, 40)
nieuweSom()
game.setGameOverMessage(true, "Finish!")
function nieuweSom () {
    if (sommen == 12) {
        game.gameOver(true)
    }
    sommen += 1
    mySprite.setPosition(80, 100)
    a = randint(1, 10)
    antwoord = a * tafel
    som = "" + a + " x " + tafel
    mySprite.sayText(som)
    goed.sayText(antwoord)
    if (randint(1, 2) == 1) {
        goed.x = 30
        fout.x = 130
        fout.sayText(antwoord + tafel)
    } else {
        goed.x = 130
        fout.x = 30
        fout.sayText(antwoord - tafel)
    }
}
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
    nieuweSom()
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    game.splash("Geeft niks!", som + " = " + antwoord)
    nieuweSom()
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Reken de som uit, en rijd met de pijltjes naar het **goede** bord! 🏎️

Hoeveel van de **12** sommen heb jij goed?

## Klaar! @showdialog

Knap gerekend! Je hebt een **functie** gemaakt, en de computer laten **kiezen** met **als ... dan ... anders**. 🌟

🔑 **Geheime code: TAFELRACER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Oefen een **andere tafel**. Verander de **3** in ``||variables:stel tafel in op 3||`` in bijvoorbeeld **7**.
2. Race tegen de klok! Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` onderaan in ``||loops:bij opstarten||``, en typ **60**.
3. Maak er **deelsommen** van. Laat de auto **antwoord : tafel** zeggen, het goede bord ``||variables:a||``, en het foute bord **a + 1** of **a - 1**. Zet ook in het splash-blok ``||variables:a||`` in plaats van ``||variables:antwoord||``.
