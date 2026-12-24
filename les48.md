# Les 48: Tafelspel met levens

## Welkom! @showdialog

Hoi! Vandaag maak je een **Tafelspel**. ✖️

Eerst kies je welke **tafel** je wilt oefenen. Dan krijg je sommen uit die tafel: keersommen en deelsommen. Je typt het antwoord.

Haal je **10 goed**? Dan heb je de tafel gehaald! Je hebt **3 levens**. Een fout is niet erg: je ziet meteen het goede antwoord. Een vrolijke **hond** doet mee. 🐶

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een hond @showdialog

**Wat:** Je maakt een achtergrond met een **hond** die meedoet.

**Waarom:** Oefenen is leuker met een maatje!

## Een achtergrond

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

Een **sprite** (zeg: sprajt) is een plaatje in je spel.

## Teken een hond

Klik op het **grijze vakje** in het blok. Teken een **hond**, en klik op **Klaar**. 🐶

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
```

## Onderaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **100** bij y.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
```

**Waarom onderaan?** De grote borden met tekst komen straks in het **midden**. Zo zie je je hond bij de grote borden.

## 🧩 Nu: welke tafel? @showdialog

**Wat:** Het spel vraagt: _Welke tafel wil je oefenen?_ Je typt een getal, bijvoorbeeld **7**.

**Waarom:** Zo oefen je precies de tafel die jij wilt.

## Een doosje voor de tafel

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **tafel**. Sleep ``||variables:stel tafel in op 0||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = 0
```

Een **variabele** is een doosje met een naam erop. 📦 In het doosje **tafel** komt het getal dat je typt.

## Vraag om een getal

Klik op ``||game:Spel||``. Sleep ``||game:ask for number||`` op de **0**. Typ in het tekstvak: **Welke tafel wil je oefenen?**

```blocks
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
```

**ask for number** is Engels voor: **vraag om een getal**. Onderaan het scherm staat in het Engels dat je je antwoord typt en op **ENTER** drukt.

## Probeer het

Zie je de vraag op de spelcomputer? Typ een tafel van **1** tot en met **10**. Je typt het getal op je **toetsenbord**, en dan druk je op **Enter**.

## 🧩 Nu: een som @showdialog

**Wat:** De computer kiest een getal van 1 tot 10, en maakt er een keersom mee. Bij de tafel van 7 is dat bijvoorbeeld **4 x 7**. Jij typt het antwoord.

**Waarom:** Daar gaat het om: oefenen!

## Een getal

Maak een variabele: **a**. Sleep ``||variables:stel a in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **1** en **10**.

```blocks
let a = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
```

## De som als tekst

Maak een variabele: **som**. Sleep ``||variables:stel som in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Klik op ``||advanced:Geavanceerd||`` en dan op ``||text:Tekst||``. Sleep ``||text:voeg samen||`` op de **0**. Klik op het **plusje**, zodat er **drie** vakjes zijn. Zet ``||variables:a||`` in het eerste vakje. Typ in het middelste vakje een **spatie**, een **x** en nog een **spatie**. Zet ``||variables:tafel||`` in het laatste vakje.

```blocks
let a = 0
let som = ""
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
```

**voeg samen** plakt stukjes aan elkaar: **4**, dan **x** met spaties eromheen, dan **7**. Samen: **4 x 7**.

## Het antwoord

Maak een variabele: **antwoord**. Sleep ``||variables:stel antwoord in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Zet op de **0** een ``||math:0 × 0||`` uit ``||math:Rekenen||``. Zet ``||variables:a||`` op de eerste 0, en ``||variables:tafel||`` op de tweede.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
```

De computer rekent het antwoord zelf uit: **4 × 7 = 28**. 🧮

## 💡 Als ... dan ... anders @showdialog

**Als** je het goede antwoord typt, **dan** krijg je een punt. **Anders** zie je het goede antwoord. 🔀

Er gebeurt dus **altijd** iets: het ene of het andere.

## Als dan anders

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan anders||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (true) {
} else {
}
```

## Klopt het?

Sleep ``||logic:0 = 0||`` op het woord **waar**. Sleep ``||game:ask for number||`` uit ``||game:Spel||`` op de **eerste 0**. Sleep ``||variables:som||`` in het tekstvak van ``||game:ask for number||``. Sleep ``||variables:antwoord||`` op de **tweede 0**.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (game.askForNumber(som) == antwoord) {
} else {
}
```

**Wat staat er?** _Als het getal dat je typt gelijk is aan het antwoord._ De vraag is de **som** zelf, bijvoorbeeld **4 x 7**.

## Goed: een punt

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` in het **dan**-deel.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (game.askForNumber(som) == antwoord) {
    info.changeScoreBy(1)
} else {
}
```

## Goed zo!

Klik op ``||game:Spel||``. Sleep ``||game:splash||`` **onder** het score-blok. Typ **Goed zo!**

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (game.askForNumber(som) == antwoord) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
}
```

**splash** is Engels voor een **groot bord** met tekst. Het blijft staan tot je op **A** drukt (de **spatiebalk**).

## Geeft niks!

Sleep nog een ``||game:splash||`` in het **anders**-deel. Typ **Geeft niks!** Klik op het **plusje**. Zet in het tweede vakje een ``||text:voeg samen||`` met **drie** vakjes: ``||variables:som||``, dan een **spatie**, een **=** en een **spatie**, en dan ``||variables:antwoord||``.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (game.askForNumber(som) == antwoord) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Geeft niks!", som + " = " + antwoord)
}
```

Typ je een fout antwoord? Dan zie je bijvoorbeeld: **Geeft niks! 4 x 7 = 28**. Zo leer je het goede antwoord meteen. 💪

## Probeer het

Typ een tafel, en dan het antwoord op de som. Je typt het getal op je **toetsenbord**, en dan druk je op **Enter**. Typ ook eens een **fout** antwoord. Zie je de goede som?

## 🧩 Nu: drie levens @showdialog

**Wat:** Je krijgt **3 levens**. Bij een fout antwoord ben je er één kwijt.

**Waarom:** Zo is het een spel. Maar rustig aan: je hebt de tijd om na te denken. ⏳

## Drie levens

Klik op ``||info:Info||``. Sleep ``||info:zet leven op 3||`` **onder** het blok ``||variables:stel tafel in op||``.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (game.askForNumber(som) == antwoord) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Geeft niks!", som + " = " + antwoord)
}
```

## Een leven minder

Sleep ``||info:verander leven met -1||`` in het **anders**-deel, **onder** het splash-blok.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
a = randint(1, 10)
som = "" + a + " x " + tafel
antwoord = a * tafel
if (game.askForNumber(som) == antwoord) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Geeft niks!", som + " = " + antwoord)
    info.changeLifeBy(-1)
}
```

Je begint met **3 levens**. ❤️❤️❤️

## 🧩 Nu: tien goed @showdialog

**Wat:** Je krijgt nu maar **één** som. Het spel moet doorgaan **tot je 10 goed hebt**.

**Waarom:** Hoe vaker je oefent, hoe beter je de tafel kent.

## 💡 Terwijl ... doe @showdialog

Het blok ``||loops:terwijl doe||`` herhaalt wat erin staat, **zolang** iets klopt. 🔁

Jouw spel wordt: **terwijl** je score kleiner is dan 10, **doe** een nieuwe som.

Na elke som kijkt de computer opnieuw. Heb je 10 punten? Dan stopt het herhalen.

## Terwijl

Klik op ``||loops:Lussen||``. Sleep ``||loops:terwijl onwaar doe||`` in ``||loops:bij opstarten||``, **onder** het blok ``||info:zet leven op 3||``. Sleep het blok ``||variables:stel a in op||`` **in** het terwijl-blok. Alle blokken eronder gaan mee.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (false) {
    a = randint(1, 10)
    som = "" + a + " x " + tafel
    antwoord = a * tafel
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
    }
}
```

**Tip:** als je een blok versleept, gaan de blokken **eronder** vanzelf mee.

## Kleiner dan 10

Sleep ``||logic:0 = 0||`` uit ``||logic:Logisch||`` op het woord **onwaar**. Klik op **=** en kies **<**. Sleep ``||info:score||`` uit ``||info:Info||`` op de **eerste 0**. Typ **10** in de tweede.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    som = "" + a + " x " + tafel
    antwoord = a * tafel
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
    }
}
```

**Wat staat er?** _Terwijl de score kleiner is dan 10, doe een som._ Elke ronde kiest de computer een **nieuw** getal **a**.

## Probeer het

Krijg je steeds een nieuwe som? Typ nu eens **drie keer** een fout antwoord. Wat gebeurt er?

## 💡 Levens op? @showdialog

Je levens zijn op, maar je krijgt **nog een som**! Hoe kan dat? 🤔

Tijdens het typen kijkt het spel **niet** naar je levens. Daarom kijk je zelf, meteen na een fout antwoord: **als** je levens op zijn, **dan** is het spel klaar.

## Levens op

Sleep ``||logic:als waar dan||`` in het **anders**-deel, **onder** het blok ``||info:verander leven met -1||``. Zet er ``||logic:0 = 0||`` op. Sleep ``||info:leven||`` uit ``||info:Info||`` op de **eerste 0**. Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` in het als-blok, en klik op **WIN** zodat er **VERLIES** staat.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    som = "" + a + " x " + tafel
    antwoord = a * tafel
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
```

**Wat staat er?** _Als je levens 0 zijn, dan is het game over._ Probeer het nog eens met drie foute antwoorden!

## 🧩 Nu: deelsommen @showdialog

**Wat:** Soms krijg je een **keersom**, en soms een **deelsom**. De computer kiest.

**Waarom:** Wie de tafel kent, kan er ook mee delen!

## 💡 Delen is keer andersom @showdialog

Je weet: **4 x 7 = 28**. ✖️

Dan weet je ook: **28 : 7 = 4**. Delen is keer **andersom**! ➗

In je spel is **a** het getal dat de computer kiest. De keersom is **a x tafel**. De deelsom is **a × tafel : tafel**, en het antwoord daarvan is **a**.

Daarom kies je geen tafel van **0**: door 0 kun je niet delen.

## Als dan anders

Sleep ``||logic:als waar dan anders||`` in het terwijl-blok, **onder** het blok van **a**. Sleep het blok ``||variables:stel som in op||`` in het **dan**-deel. De blokken eronder gaan mee. Sleep het **als**-blok met de vraag daarna terug, **onder** het als-anders-blok. Het antwoord-blok blijft in het **dan**-deel.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    if (true) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
```

## Kop of munt

Sleep ``||logic:0 = 0||`` op het woord **waar**. Zet op de **eerste 0** een ``||math:kies willekeurig 0 tot 10||``. Typ **1** en **2**. Typ in de tweede 0 een **1**.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    if (randint(1, 2) == 1) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
```

De computer kiest **1** of **2**. Net als kop of munt: de helft van de keren is het **1**, en krijg je een keersom. 🪙

## De deelsom

Dupliceer het blok ``||variables:stel som in op||`` en zet de kopie in het **anders**-deel. Sleep in de kopie een ``||math:0 × 0||`` op het **eerste** vakje, met ``||variables:a||`` en ``||variables:tafel||`` erin. Typ in het middelste vakje een **spatie**, een **:** en een **spatie**.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    if (randint(1, 2) == 1) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
        som = "" + a * tafel + " : " + tafel
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
```

Nu staat er bijvoorbeeld **28 : 7**.

## Het antwoord is a

Sleep ``||variables:stel antwoord in op 0||`` **onder** het nieuwe som-blok in het **anders**-deel. Zet ``||variables:a||`` op de **0**.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    if (randint(1, 2) == 1) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
        som = "" + a * tafel + " : " + tafel
        antwoord = a
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
```

**28 : 7 = 4**, en **4** is precies het getal **a**. 🎯

## 🧩 Nu: het einde @showdialog

**Wat:** Heb je **10 goed**? Dan is het spel klaar, en heb je de tafel gehaald! Zijn je levens eerder op? Dan heb je **goed geoefend**. 🌟

## Tafel gehaald

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **onderaan** in ``||loops:bij opstarten||``, **onder** het terwijl-blok.

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
while (info.score() < 10) {
    a = randint(1, 10)
    if (randint(1, 2) == 1) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
        som = "" + a * tafel + " : " + tafel
        antwoord = a
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
game.gameOver(true)
```

De computer komt hier pas als het terwijl-blok **klaar** is: als je 10 punten hebt.

## Jouw eigen tekst

Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onder** het blok ``||info:zet leven op 3||``. Klik op **GAME OVER!** en typ **Tafel gehaald!**

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
game.setGameOverMessage(true, "Tafel gehaald!")
while (info.score() < 10) {
    a = randint(1, 10)
    if (randint(1, 2) == 1) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
        som = "" + a * tafel + " : " + tafel
        antwoord = a
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
game.gameOver(true)
```

**Waarom daar?** Het moet **boven** het terwijl-blok staan. De computer doet de blokken **van boven naar beneden**: eerst de tekst klaarzetten, dan pas spelen. ✏️

## Ook als je levens op zijn

Dupliceer dat blok en zet de kopie eronder. Klik op **WIN** zodat er **VERLIES** staat. Typ **Goed geoefend!**

```blocks
let a = 0
let som = ""
let antwoord = 0
let tafel = 0
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . f f . . . .
    . . . . . . . . . f e e f . . .
    . . . . . . . . . e e e e . . .
    . . . . . . . . . e f e e f f .
    . . . . . . . . . e e e e f f .
    . . e . . . . . . e e e e . . .
    . . e . . . . . e e e e . . . .
    . . . e e e e e e e e e . . . .
    . . . e d d d d d d d e . . . .
    . . . e e e e e e e e e . . . .
    . . . e . e . . . e . e . . . .
    . . . e . e . . . e . e . . . .
    . . . f . f . . . f . f . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 100)
tafel = game.askForNumber("Welke tafel wil je oefenen?")
info.setLife(3)
game.setGameOverMessage(true, "Tafel gehaald!")
game.setGameOverMessage(false, "Goed geoefend!")
while (info.score() < 10) {
    a = randint(1, 10)
    if (randint(1, 2) == 1) {
        som = "" + a + " x " + tafel
        antwoord = a * tafel
    } else {
        som = "" + a * tafel + " : " + tafel
        antwoord = a
    }
    if (game.askForNumber(som) == antwoord) {
        info.changeScoreBy(1)
        game.splash("Goed zo!")
    } else {
        game.splash("Geeft niks!", som + " = " + antwoord)
        info.changeLifeBy(-1)
        if (info.life() == 0) {
            game.gameOver(false)
        }
    }
}
game.gameOver(true)
```

Ook als je levens op zijn, heb je **goed geoefend**. Want van elke som leer je iets!

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Kies een tafel van **1** tot en met **10**, en haal er **10 goed**! Je typt het getal op je **toetsenbord**, en dan druk je op **Enter**. 🐶

Lukt het? Probeer dan een **moeilijkere** tafel.

## Klaar! @showdialog

Goed geoefend! Je hebt een spel gemaakt dat **herhaalt** met ``||loops:terwijl doe||``, en dat zelf **keersommen en deelsommen** maakt. 🌟

🔑 **Geheime code: TAFELHELD**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat je hond **Woef!** zeggen bij een goed antwoord. Zet ``||sprites:mySprite zeg :)||`` **boven** het blok **Goed zo!**
2. Speel een **geluid** bij een goed antwoord. Kijk bij ``||music:Muziek||``.
3. Maak het **moeilijker** na 5 goed. Zet een ``||logic:als||``-blok onder het blok van **a**: als de score groter is dan 5, kies dan **a** van **6** tot **10**. Die sommen zijn het lastigst!
