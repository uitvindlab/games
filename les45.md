# Les 45: Quizspel

## Welkom! @showdialog

Hoi! Vandaag maak je een **Quizspel**. ❓

Een slimme **uil** stelt vragen. Wie het spel speelt, geeft antwoord. Elk goed antwoord is een **punt**!

Het leukste: **jij** bedenkt de vragen. Over dieren, over voetbal, over je klas... Wat jij maar wilt! 🦉

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de quizmaster @showdialog

**Wat:** Je maakt een achtergrond met een **uil**: de quizmaster.

**Waarom:** Een quiz heeft altijd iemand die de vragen stelt!

## Een achtergrond

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Kies een **kleur** die je mooi vindt.

```blocks
scene.setBackgroundColor(11)
```

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het achtergrond-blok.

```blocks
scene.setBackgroundColor(11)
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

## Teken een uil

Klik op het **grijze vakje** in het blok. Teken een **uil** met grote ogen, of een ander slim dier. Klik op **Klaar**. 🦉

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
```

## Bovenaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **18** bij y.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
```

**Waarom bovenaan?** De vragen komen straks in het **midden** van het scherm. Zo blijft je uil erboven zitten en kijkt hij mee. 🦉

## Welkom

Klik op ``||game:Spel||``. Sleep ``||game:splash||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het tekstvak en typ **Welkom bij mijn quiz!**

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
```

**splash** is Engels voor een **groot bord** met tekst. Het blijft staan tot je op **A** drukt.

## Probeer het

Zie je het welkomstbord op de spelcomputer? Druk op de **spatiebalk** (knop **A**) om het weg te klikken.

## 🧩 Nu: de eerste vraag @showdialog

**Wat:** De uil vraagt: _Is de zon een ster?_ Druk je op **A** (ja), dan is het **goed**. Druk je op **B** (nee), dan is het **fout**.

**Waarom:** Zo werkt een quiz!

## 💡 Als ... dan ... anders @showdialog

Je kent **als ... dan** al. Er is ook **als ... dan ... anders**. 🔀

**Als** het antwoord ja is, **dan** krijg je een punt. **Anders** krijg je geen punt.

Er gebeurt dus **altijd** iets: het ene of het andere.

## Als dan anders

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan anders||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (true) {
} else {
}
```

## Een vraag

Klik op ``||game:Spel||``. Sleep ``||game:vraag||`` op het woord **waar**.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("")) {
} else {
}
```

**vraag** wacht tot de speler op **A** of **B** drukt. **A** betekent **ja**, **B** betekent **nee**.

Onderaan het scherm staat straks in het Engels **A = OK, B = CANCEL**. Dat betekent hier ook: **A** is ja, **B** is nee.

## Typ je vraag

Typ in het blok ``||game:vraag||``: **Is de zon een ster?** Klik op het **plusje** en typ in het tweede vakje: **A = ja, B = nee**.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
} else {
}
```

Het tweede vakje komt in het klein onder de vraag. Zo weet de speler welke knop wat is.

**Let op:** gebruik **geen** letters met puntjes of streepjes, zoals **ë** of **é**. Die kent de spelcomputer niet.

## Goed: een punt

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` in het **dan**-deel.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
} else {
}
```

De zon **is** een ster! Wie op **A** (ja) drukt, krijgt dus een punt. ⭐

## Goed zo!

Sleep ``||game:splash||`` **onder** het score-blok. Typ **Goed zo!**

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
}
```

## Fout

Sleep nog een ``||game:splash||`` in het **anders**-deel. Typ **Helaas, fout!**

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

Wie op **B** (nee) drukt, heeft het fout. Die krijgt geen punt.

## Probeer het

Klik weg wat er op de spelcomputer staat. Beantwoord de vraag: knop **A** is de **spatiebalk**, knop **B** is de **Enter**-toets. Krijg je bij **ja** een punt?

## 🧩 Nu: een vraag met nee @showdialog

**Wat:** De tweede vraag is: _Kan een pinguin vliegen?_ Het goede antwoord is **nee**!

**Waarom:** Anders is het altijd **A**, en dat is te makkelijk. 😉

## Een kopie

Klik met de **rechter muisknop** op ``||logic:als||`` van je vraag. Kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

**Dupliceren** kopieert het hele blok, met alles erin.

## Typ de tweede vraag

Typ in de **kopie** de vraag: **Kan een pinguin vliegen?**

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

## Wissel om

Het goede antwoord is nu **nee**. Sleep in de kopie het **Helaas**-blok naar het **dan**-deel. Sleep het score-blok en het **Goed zo**-blok naar het **anders**-deel.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
```

Nu krijg je een punt bij **B** (nee). 🐧

## 🧩 Nu: een rekenvraag @showdialog

**Wat:** De derde vraag is: _Hoeveel poten heeft een spin?_ Nu typ je een **getal** als antwoord.

**Waarom:** Niet elke vraag is ja of nee!

## Nog een kopie

Dupliceer de **eerste** vraag nog een keer. Zet de kopie **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

## Vergelijken

Klik op ``||logic:Logisch||``. Sleep ``||logic:0 = 0||`` op de ``||game:vraag||`` in de **nieuwe** kopie. Gooi het oude vraag-blok weg in de prullenbak (de gereedschapskist).

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
if (0 == 0) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

Met ``||logic:0 = 0||`` kijkt de computer of **twee dingen gelijk** zijn.

## Vraag om een getal

Klik op ``||game:Spel||``. Sleep ``||game:ask for number||`` op de **eerste 0**.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
if (game.askForNumber("") == 0) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

**ask for number** is Engels voor: **vraag om een getal**.

## Typ de rekenvraag

Typ in ``||game:ask for number||``: **Hoeveel poten heeft een spin?** Typ rechts van het **=** het goede antwoord: **8**.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
if (game.askForNumber("Hoeveel poten heeft een spin?") == 8) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
```

**Wat staat er nu?** _Als het getal dat je typt gelijk is aan 8._ 🕷️

Bij deze vraag staat er in het Engels: **Type your response using your keyboard and hit ENTER**. Dat betekent: typ je antwoord op je toetsenbord en druk op **Enter**.

## 🧩 Nu: het einde @showdialog

**Wat:** Na de laatste vraag is de quiz **klaar**. Je ziet je **score**: hoeveel vragen je goed had.

## Einde

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
if (game.askForNumber("Hoeveel poten heeft een spin?") == 8) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
game.gameOver(true)
```

## Jouw eigen tekst

Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **boven** het blok ``||game:game over WIN||``. Klik op **GAME OVER!** en typ **Quiz klaar!**

```blocks
scene.setBackgroundColor(11)
let mySprite = sprites.create(img`
    . . e e . . . . . . . . e e . .
    . . e e e e e e e e e e e e . .
    . e e e e e e e e e e e e e e .
    . e 1 1 1 1 e e e e 1 1 1 1 e .
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    e 1 1 f f 1 1 e e 1 1 f f 1 1 e
    . e 1 1 1 1 e 4 4 e 1 1 1 1 e .
    . e e e e e e 4 4 e e e e e e .
    . e e d d d e e e e d d d e e .
    . e d d d d d d d d d d d d e .
    . e d d e d d e d d e d d d e .
    . e d d d d d d d d d d d d e .
    . . e d d e d d e d d e d d e .
    . . e e d d d d d d d d e e . .
    . . . e e e e e e e e e e . . .
    . . . . 4 4 . . . . 4 4 . . . .
    `, SpriteKind.Player)
mySprite.setPosition(80, 18)
game.splash("Welkom bij mijn quiz!")
if (game.ask("Is de zon een ster?", "A = ja, B = nee")) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
if (game.ask("Kan een pinguin vliegen?", "A = ja, B = nee")) {
    game.splash("Helaas, fout!")
} else {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
}
if (game.askForNumber("Hoeveel poten heeft een spin?") == 8) {
    info.changeScoreBy(1)
    game.splash("Goed zo!")
} else {
    game.splash("Helaas, fout!")
}
game.setGameOverMessage(true, "Quiz klaar!")
game.gameOver(true)
```

**Waarom boven?** De computer doet de blokken **van boven naar beneden**. Eerst moet hij weten wat er op het eindbord komt, en dan pas stoppen. ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Speel je eigen quiz! Knop **A** is de **spatiebalk**, knop **B** is de **Enter**-toets.

Bij de rekenvraag typ je het getal op je toetsenbord, en druk je op **Enter**. Laat ook eens iemand anders je quiz spelen! 🦉

## Klaar! @showdialog

Slim! Je hebt een quiz gemaakt met **als ... dan ... anders**, en met vragen die **jij** hebt bedacht. 🌟

🔑 **Geheime code: SLIMMERIK**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Verander alle vragen in **je eigen vragen**. Over je lievelingsdier, je school of je club!
2. Maak er **5 vragen** van. Gebruik **Dupliceren**.
3. Laat de uil iets **zeggen** bij een goed antwoord. Zoek ``||sprites:mySprite zeg :)||``.
