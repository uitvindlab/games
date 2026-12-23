# Les 46: Rekenspel

## Welkom! @showdialog

Hoi! Vandaag maak je een **Rekenspel**. ➕

Je **robot** roept een som, bijvoorbeeld **3 + 4**. Uit de lucht vallen **ballen met getallen**. Vang de bal met het **goede antwoord**!

Goed gevangen? Dan krijg je een **punt** en een nieuwe som. Vang je een **fout** antwoord, dan ben je een **leven** kwijt. 🤖

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een rekenrobot @showdialog

**Wat:** Je maakt een robot die onderaan het scherm heen en weer rijdt.

**Waarom:** Met de robot vang je straks de goede antwoorden.

## Een lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Kies **lichtblauw**.

```blocks
scene.setBackgroundColor(9)
```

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

Een **sprite** (zeg: sprajt) is een plaatje in je spel dat kan bewegen.

## Teken een robot

Klik op het **grijze vakje** in het blok. Teken een **robot**, en klik op **Klaar**. 🤖

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
```

## Onderaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **104** bij y.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
```

## Alleen opzij

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het **plusje** en typ bij **vy** een **0**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
```

**vy 0**: je robot rijdt alleen **links en rechts**. ↔️

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
```

## 🧩 Nu: een som @showdialog

**Wat:** De computer kiest **twee getallen**, en je robot zegt de som: bijvoorbeeld **3 + 4**.

**Waarom:** Daar gaat het spel om!

## 💡 Wat is een functie? @showdialog

Een **functie** is een rijtje blokken met een **naam**. 📜

Net als een recept: _pannenkoeken bakken_. Je schrijft het recept één keer op. Daarna zeg je alleen nog: **bak pannenkoeken!** En dan gebeurt alles wat in het recept staat.

Jouw functie heet **nieuweSom**. Die maakt steeds een nieuwe som.

## Een functie

Klik op ``||advanced:Geavanceerd||`` en dan op ``||functions:Functies||``. Klik op **Maak een functie...** Typ **nieuweSom** en klik op **Klaar**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
function nieuweSom () {
}
```

Er staat nu een blok ``||functions:functie nieuweSom||`` in het werkveld. Nog leeg.

## 💡 Een doosje voor een getal @showdialog

Een **variabele** is een doosje met een **naam** erop. 📦

Je maakt twee doosjes: **a** en **b**. In elk doosje stopt de computer een **willekeurig getal** van 1 tot 10. Dat zijn de twee getallen van de som.

## Doosje a

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **a**. Sleep ``||variables:stel a in op 0||`` **in** de functie. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **1** en **10**.

```blocks
let a = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
function nieuweSom () {
    a = randint(1, 10)
}
```

## Doosje b

Maak nog een variabele: **b**. Zet ``||variables:stel b in op||`` met ``||math:kies willekeurig 1 tot 10||`` **onder** het blok van **a**.

```blocks
let a = 0
let b = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
}
```

**Tip:** dupliceer het blok van **a**, en kies **b** bij het pijltje.

## De robot praat

Sleep ``||sprites:mySprite zeg :)||`` uit ``||sprites:Sprites||`` **onderaan** in de functie.

```blocks
let a = 0
let b = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText(":)")
}
```

## De robot zegt de som

Klik op ``||advanced:Geavanceerd||`` en dan op ``||text:Tekst||``. Sleep ``||text:voeg samen||`` op de **:)**. Klik op het **plusje**, zodat er **drie** vakjes zijn. Zet in het eerste vakje ``||variables:a||``, typ in het middelste vakje een **spatie**, een **+** en nog een **spatie**, en zet in het laatste vakje ``||variables:b||``.

```blocks
let a = 0
let b = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
```

**voeg samen** plakt stukjes aan elkaar: **3**, dan **+** met spaties eromheen, dan **4**. Samen: **3 + 4**.

## Roep de functie aan

Klik op ``||functions:Functies||``. Sleep ``||functions:aanroep nieuweSom||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let a = 0
let b = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
```

**Aanroepen** betekent: _doe nu wat in de functie staat!_ Klik een paar keer op het **rondje met het pijltje**. Zegt je robot steeds een **andere som**?

## 🧩 Nu: het goede antwoord @showdialog

**Wat:** Om de 2 seconden valt er een bal met het **goede antwoord**.

**Waarom:** Die moet je vangen!

## Om de 2 seconden

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **2000**.

```blocks
let a = 0
let b = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
})
```

## Een bal

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het nieuwe blok.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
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

Een **projectiel** beweegt **vanzelf**. Is het van het scherm af, dan ruimt de computer het op.

## Teken een bal

Klik op het **grijze vakje** en teken een **roze bal**. Klik op **Klaar**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 50, 50)
})
```

## Naar beneden

Typ bij **vx** een **0** en bij **vy** **30**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
})
```

**vy 30** is rustig vallen. Zo heb je tijd om te rekenen. 🧮

## Uit de hele lucht

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok en kies **projectile**. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||``. Typ **10** en **150**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
})
```

## Het antwoord

Sleep ``||sprites:mySprite zeg :)||`` **onder** het vorige blok en kies **projectile**. Sleep ``||math:0 + 0||`` uit ``||math:Rekenen||`` op de **:)**. Zet ``||variables:a||`` op de eerste 0 en ``||variables:b||`` op de tweede.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
})
```

De computer rekent **a + b** zelf uit. De bal zegt dus het **goede antwoord**! 🎯

## Een goede bal

Sleep ``||sprites:stel mySprite in op soort Player||`` **onderaan** in het blok. Kies **projectile** en kies **Food**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
```

**Food** is het soort voor **goede** ballen. Zo weet de computer welke bal goed is.

## Probeer het

Vallen er ballen met het **goede antwoord** van de som? Reken maar na! 🧮

## 🧩 Nu: vangen @showdialog

**Wat:** Vang je een goede bal? Dan krijg je een **punt** en een **nieuwe som**. Alle ballen die nog vallen, verdwijnen: die horen bij de **oude** som.

## Als je een goede bal vangt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Food**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

## Een punt

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` **in** het overlap-blok.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
})
```

## Weg met de goede ballen

Sleep ``||sprites:vernietig alle sprites van soort Player||`` uit ``||sprites:Sprites||`` **onder** het score-blok. Kies **Food**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
})
```

## En de foute

Dupliceer dat blok en zet het eronder. Kies **Enemy**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
})
```

**Enemy** (vijand) wordt straks het soort voor **foute** ballen.

## Een nieuwe som

Sleep ``||functions:aanroep nieuweSom||`` uit ``||functions:Functies||`` **onderaan** in het overlap-blok.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
```

Zie je? De functie gebruik je nu **twee keer**. Je hoeft het recept maar één keer te schrijven. 📜

## 🧩 Nu: foute antwoorden @showdialog

**Wat:** Elke anderhalve seconde valt er een bal met een **fout** antwoord.

**Waarom:** Anders vang je gewoon alles. Nu moet je echt **rekenen**!

## Een kopie

Dupliceer het blok ``||game:bij spel update elke 2000 ms||``. Zet de kopie op een **lege plek** en typ **1500**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
```

## Een fout antwoord

Sleep in de kopie een ``||math:0 + 0||`` op een lege plek. Sleep het blok ``||math:a + b||`` uit het zeg-blok naar de **eerste 0**. Zet op de **tweede 0** een ``||math:kies willekeurig 1 tot 3||``. Zet het geheel terug in het zeg-blok.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Food)
})
```

**a + b + 1, 2 of 3**: net **te veel**. Dat is dus **fout**!

## Een foute bal

Kies in de kopie bij ``||sprites:stel projectile in op soort||`` **Enemy** in plaats van **Food**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Enemy)
})
```

## Als je een foute bal vangt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Weg ermee

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Au, een leven

Sleep ``||info:verander leven met -1||`` uit ``||info:Info||`` **onder** het vernietig-blok.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Drie levens

Sleep ``||info:zet leven op 3||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
info.setLife(3)
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

Je begint met **3 levens**. Zijn ze op, dan stopt het spel. ❤️❤️❤️

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let a = 0
let b = 0
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . 5 5 . . . . . . .
    . . . . . . . f f . . . . . . .
    . . . b b b b b b b b b b . . .
    . . b b b b b b b b b b b b . .
    . . b b 9 9 b b b b 9 9 b b . .
    . . b b 9 f b b b b 9 f b b . .
    . . b b b b b b b b b b b b . .
    . . b b b 2 2 2 2 2 2 b b b . .
    . . b b b b b b b b b b b b . .
    . . . . b b b b b b b b . . . .
    . . b b 8 8 8 8 8 8 8 8 b b . .
    . b b 8 8 8 5 8 5 8 8 8 8 b b .
    . b b 8 8 8 8 8 8 8 8 8 8 b b .
    . . . . 8 8 8 8 8 8 8 8 . . . .
    . . . . b b . . . . b b . . . .
    . . . b b b . . . . b b b . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 104)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
nieuweSom()
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
function nieuweSom () {
    a = randint(1, 10)
    b = randint(1, 10)
    mySprite.sayText("" + a + " + " + b)
}
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    sprites.destroyAllSpritesOfKind(SpriteKind.Food)
    sprites.destroyAllSpritesOfKind(SpriteKind.Enemy)
    nieuweSom()
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 3 3 3 3 . . . .
        . . 3 3 3 3 3 3 3 3 . .
        . 3 3 1 1 3 3 3 3 3 3 .
        . 3 1 3 3 3 3 3 3 3 3 .
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        3 3 3 3 3 3 3 3 3 3 3 3
        . 3 3 3 3 3 3 3 3 3 3 .
        . 3 3 3 3 3 3 3 3 3 3 .
        . . 3 3 3 3 3 3 3 3 . .
        . . . . 3 3 3 3 . . . .
        `, 0, 30)
    projectile.x = randint(10, 150)
    projectile.sayText(a + b + randint(1, 3))
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Reken de som uit, en rijd met de pijltjes naar de **goede** bal! 🤖🧮

Hoeveel sommen haal jij?

## Klaar! @showdialog

Knap gerekend! Je hebt een **functie** gemaakt die je **twee keer** gebruikt, en de computer laten **rekenen**. 🌟

🔑 **Geheime code: REKENWONDER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak ook foute antwoorden die **kleiner** zijn. Dupliceer de foute bal, en maak er **a + b - 1, 2 of 3** van.
2. Maak er **keersommen** van: verander de **+** in een **×**. Vergeet de **zeg**-blokken niet!
3. Laat je spel een **geluid** maken bij een goed antwoord.
