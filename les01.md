# Les 1: Je poppetje loopt met de pijltjes

## Welkom! @showdialog

Hoi! Vandaag maak je je **eigen computerspel**. 🎮

Je tekent een **poppetje** en laat het rondlopen met de **pijltjes**. Precies zoals in echte spellen.

Dit heb je nodig: alleen je computer. Heb je een spelcomputer voor MakeCode Arcade? Leuk, dan kun je je spel er aan het eind op zetten. Maar het hoeft niet.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

## Eén blok staat klaar

Kijk naar het werkveld. Daar staat al het blok ``||loops:bij opstarten||``.

Alles wat je in **bij opstarten** zet, gebeurt **één keer**, als het spel begint. Daar maken we straks je poppetje.

## 💡 Wat is een sprite? @showdialog

In een spel heet een poppetje een **sprite** (zeg: sprajt). 👾

Een sprite is een plaatje dat kan **bewegen**. Jouw held is een sprite, maar een munt of een monster ook.

**Wat:** Nu maak je jouw eerste sprite.

**Waarom:** Zonder held valt er niks te spelen!

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** het blok ``||loops:bij opstarten||``.

```blocks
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

## Teken je poppetje

Klik op het **grijze vakje** in het blok. Teken je poppetje, of kies er een bij **Gallerij**. Klik daarna op **Klaar**.

```blocks
let mySprite = sprites.create(img`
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

**Tip:** kies links een kleur en klik op de vakjes. Met het **gummetje** haal je een vakje weg.

## Kijk eens

Kijk naar de spelcomputer rechtsonder. Staat jouw poppetje **in het midden** van het scherm? 🙋

## 🧩 Nu: lopen met de pijltjes @showdialog

**Wat:** Je poppetje gaat lopen als je op de pijltjes drukt.

**Waarom:** Een held die stilstaat, is geen held.

## Lopen met knoppen

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onder** het sprite-blok.

```blocks
let mySprite = sprites.create(img`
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
controller.moveSprite(mySprite)
```

**Wat doet dit blokje?** Nu luistert je sprite naar de **pijltjes**. Omhoog, omlaag, links en rechts.

## Probeer het

Druk op de **pijltjes** van je toetsenbord. Of klik op het **kruis** van de spelcomputer.

Loopt je poppetje mee? Loop nu eens helemaal naar de **rand**. Oei, waar is hij gebleven? 🙈

## 🧩 Nu: binnen het scherm blijven @showdialog

**Wat:** Je zorgt dat je poppetje niet meer van het scherm af kan lopen.

**Waarom:** Als je held wegloopt, kun je hem niet meer zien. Dan kun je ook niet spelen.

## Blijf in het scherm

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onder** het blok met de knoppen.

```blocks
let mySprite = sprites.create(img`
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
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
```

**Wat doet dit blokje?** De rand van het scherm wordt een **muur**. Je sprite kan er niet meer doorheen.

**Tip:** zoek je het blok niet? Typ **scherm** in het zoekvak boven de blokjes.

## Probeer het

Loop weer naar de rand. Blijft je poppetje nu netjes **in beeld**? 🧱

Zie je hem niet meer? Klik dan op het **rondje met het pijltje** onder het scherm van de spelcomputer. Dan begint het spel opnieuw.

## 🧩 Nu: sneller en mooier @showdialog

**Wat:** Je poppetje gaat sneller lopen en je spel krijgt een kleur.

**Waarom:** Zo maak je het spel van jou. Jij bent de baas over hoe het eruitziet!

## Hoe snel?

Klik op het **plusje** in het blok ``||controller:verplaats mySprite met knoppen||``.

```blocks
let mySprite = sprites.create(img`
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
controller.moveSprite(mySprite, 100, 100)
mySprite.setStayInScreen(true)
```

**Wat zie je?** Er komen twee getallen bij: **vx** en **vy**. Dat is de snelheid opzij (**x**) en omhoog of omlaag (**y**).

## Sneller!

Typ bij **vx** en bij **vy** het getal **150**.

```blocks
let mySprite = sprites.create(img`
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
controller.moveSprite(mySprite, 150, 150)
mySprite.setStayInScreen(true)
```

**Waarom 150?** Een groter getal is **sneller**. 100 is gewoon, 150 is een sprintje. 🏃

## Een achtergrond

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let mySprite = sprites.create(img`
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
controller.moveSprite(mySprite, 150, 150)
mySprite.setStayInScreen(true)
scene.setBackgroundColor(0)
```

**Wat doet dit blokje?** Het kleurt het hele scherm achter je sprite.

## Kies een kleur

Klik op het **kleurenrondje** in het blok en kies **groen**. Net als gras! 🌱

```blocks
let mySprite = sprites.create(img`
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
controller.moveSprite(mySprite, 150, 150)
mySprite.setStayInScreen(true)
scene.setBackgroundColor(7)
```

**Tip:** je mag ook een andere kleur kiezen. Kies er wel een die anders is dan je poppetje, anders zie je hem niet.

## Probeer het

Loop rond met de pijltjes. Gaat je poppetje nu **sneller**? Staat hij op een **groene** achtergrond?

## Op groot scherm

Klik op de knop met de **vier pijltjes** naast de spelcomputer. Nu speel je je spel op het **hele scherm**! 🖥️

Klik nog een keer op die knop om terug te gaan.

## Heb je een echte spelcomputer?

Heb je een **spelcomputer** voor in je hand, zoals de **Kitronik ARCADE**? Dan kun je je spel er nu op zetten! 🎮

Kijk samen met een volwassene op **uitvindlab.nl/games/spelcomputer**. Daar staat stap voor stap hoe het moet.

Geen spelcomputer? Geen probleem. Je spel werkt ook gewoon hier op het scherm.

## Klaar! @showdialog

Goed gedaan! Je hebt je eerste **spel** gemaakt, met je eigen held. 🌟

🔑 **Geheime code: PIXELHELD**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Teken een **nieuw** poppetje. Een robot, een kat of een ridder?
2. Maak **vx** groot en **vy** klein. Wat gebeurt er nu als je loopt?
3. Haal het blok ``||sprites:blijf in het scherm||`` weg en zet het weer terug. Zie je het verschil?
