# Les 11: Mollen meppen

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Mollen meppen**. 🔨

Er zit een **mol** in het gras. Steeds springt hij naar een andere plek. Loop er snel heen met je **hamer** en druk op **A**: mep!

Elke mep is een **punt**. Hoeveel mollen mep jij in **30 seconden**?

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een grasveld en een mol @showdialog

**Wat:** Je maakt een groen grasveld met een mol erop.

**Waarom:** Zonder mol valt er niks te meppen!

## Een grasveld

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **groen**.

```blocks
scene.setBackgroundColor(7)
```

Nu is je hele scherm groen, net als gras. 🌱

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

De mol is een sprite. Je hamer straks ook.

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

**Wat doet dit blokje?** Het maakt een sprite en stopt hem in een doosje met de naam **mySprite**. Dat is Engels voor "mijn sprite".

## Een doosje voor de mol

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **mol** en klik op **Ok**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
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

**Waarom een eigen naam?** Straks heb je twee sprites. Met een goede naam weet je meteen welke wat is.

## Teken een mol

Klik op het **grijze vakje** in het blok. Teken een mol, of kies een dier bij **Gallerij**. Klik daarna op **Klaar**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
```

**Tip:** een bruine mol zie je goed op het groene gras.

## 💡 Een verrassingsplek @showdialog

Het scherm is **160** puntjes breed en **120** puntjes hoog. 🗺️

**x** zegt hoe ver naar **rechts**. **y** zegt hoe ver naar **beneden**.

Met ``||math:kies willekeurig||`` kiest de computer **zelf** een getal. Net als een dobbelsteen: je weet nooit wat er komt. 🎲

## De mol op een verrassingsplek

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **mol**. Sleep ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||`` op de **0** bij **x**. Typ **10** en **150**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), 0)
```

Nu staat de mol steeds ergens anders, van links naar rechts.

## Ook bij y

Sleep nog een ``||math:kies willekeurig 0 tot 10||`` op de **0** bij **y**. Typ **10** en **110**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
```

**Waarom 10 en 110?** Dan blijft de mol helemaal op het scherm, en niet half over de rand.

## Probeer het

Klik een paar keer op het **rondje met het pijltje** onder het scherm van de spelcomputer. Staat de mol elke keer op een **andere plek**?

## 🧩 Nu: een hamer @showdialog

**Wat:** Je maakt een hamer die je met de **pijltjes** bestuurt.

**Waarom:** Met de hamer ga je de mol meppen!

## Nog een sprite

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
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

**Let op:** er staat misschien **mySprite2** in het nieuwe blok. Die naam veranderen we nu.

## Een doosje voor de hamer

Klik op het pijltje bij de naam en kies **Nieuwe variabele...** Typ **hamer** en klik op **Ok**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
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

## Teken een hamer

Klik op het **grijze vakje** in het hamer-blok. Teken een hamer, en klik op **Klaar**. 🔨

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
```

**Tip:** maak de hamer net zo groot als de mol. Dan raak je hem makkelijker.

## Lopen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **hamer**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
```

**Wat doet dit blokje?** Nu luistert de hamer naar de **pijltjes**.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies **hamer**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
```

Nu kan de hamer niet meer van het scherm af lopen. De rand is een **muur**. 🧱

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Loopt je hamer naar de mol?

Druk eens op de **spatiebalk**. Er gebeurt nog niks. Dat gaan we veranderen!

## 💡 Een knop-blok @showdialog

Een knop-blok is net een **deurbel**. 🔔 Er gebeurt pas iets als iemand **drukt**.

Het blok ``||controller:op A knop ingedrukt||`` wacht tot jij op **A** drukt. Dan doet het wat erin staat.

Op je toetsenbord is **A** de **spatiebalk**.

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

**Let op:** dit blok zet je **niet** in bij opstarten. Het staat los, en wacht op jou.

## 💡 Als ... dan @showdialog

Je doet elke dag dingen met **als ... dan**. ☔

**Als** het regent, **dan** pak je een paraplu. Regent het niet? Dan laat je hem thuis.

In je spel: **als** de hamer de mol raakt, **dan** krijg je een punt. Mis je? Dan niet!

## Als ... dan

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan||`` **in** het blok ``||controller:op A knop ingedrukt||``.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (true) {
    }
})
```

**Wat doet dit blokje?** Wat erin staat, gebeurt **alleen** als het klopt wat er bovenaan staat.

## Raakt de hamer de mol?

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:mySprite overlapt met otherSprite||`` op het woord **waar**. Kies bij het eerste pijltje **hamer** en bij het tweede **mol**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
    }
})
```

**Wat staat er nu?** _Als hamer overlapt met mol._ **Overlappen** betekent: ze liggen over elkaar heen. Dus: als je hamer de mol raakt!

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **in** het blok ``||logic:als dan||``.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
    }
})
```

**Wat doet dit blokje?** De **score** telt je punten. Bij elke mep komt er **1** bij. 🏆

## De mol vlucht

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het score-blok. Kies **mol** en zet er weer twee keer ``||math:kies willekeurig||`` in: **10 tot 150** en **10 tot 110**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
```

**Tip:** klik met de **rechter muisknop** op het verplaats-blok in bij opstarten en kies **Dupliceren**. Dan krijg je een kopie, met de getallen er al in!

## Probeer het

Loop met de pijltjes naar de mol. Sta je erop? Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken.

Krijg je een **punt** en springt de mol weg? Druk ook eens op A als je **naast** de mol staat. Dan krijg je niks!

## 🧩 Nu: een snelle mol @showdialog

**Wat:** De mol springt **vanzelf** naar een nieuwe plek, elke seconde.

**Waarom:** Nu kun je rustig naar de mol lopen. Dat is te makkelijk!

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw.

**ms** betekent milliseconde. **1000 ms** is precies **1 seconde**.

## Elke seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Klik op **500** en kies **1 seconde**, of typ **1000**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
})
```

## Spring, mol!

Zet nog een ``||sprites:verplaats mySprite naar x y||`` met **mol** en twee keer ``||math:kies willekeurig||`` **in** het blok ``||game:bij spel update||``.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
    mol.setPosition(randint(10, 150), randint(10, 110))
})
```

**Tip:** ook hier kun je **Dupliceren** gebruiken.

## Probeer het

Kijk naar de mol. Springt hij nu **elke seconde** naar een nieuwe plek? Wees snel met je hamer! ⚡

## 🧩 Nu: 30 seconden @showdialog

**Wat:** Het spel duurt **30 seconden**. Daarna zie je je score.

**Waarom:** Zo wordt het spannend. Hoeveel mollen mep je voordat de tijd op is?

## Begin bij 0

Sleep ``||info:zet score op 0||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
info.setScore(0)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
    mol.setPosition(randint(10, 150), randint(10, 110))
})
```

Nu begint iedereen eerlijk met **0** punten.

## Start de klok

Sleep ``||info:start aftellen 10 (s)||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
info.setScore(0)
info.startCountdown(30)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
    mol.setPosition(randint(10, 150), randint(10, 110))
})
```

Bovenaan komt een **klok** die terugtelt van **30** naar **0**. ⏱️

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` uit ``||info:Info||`` naar een **lege plek**.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
info.setScore(0)
info.startCountdown(30)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
    mol.setPosition(randint(10, 150), randint(10, 110))
})
info.onCountdownEnd(function () {
})
```

## Game over

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het blok ``||info:op einde van het aftellen||``.

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
info.setScore(0)
info.startCountdown(30)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
    mol.setPosition(randint(10, 150), randint(10, 110))
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Als de tijd op is, stopt het spel. Je ziet je score. 🏅

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
scene.setBackgroundColor(7)
let mol = sprites.create(img`
    . . . . . e e e e e e . . . . .
    . . . e e e e e e e e e e . . .
    . . e e e e e e e e e e e e . .
    . e e e f f e e e e f f e e e .
    . e e e f 1 e e e e f 1 e e e .
    . e e e e e e d d e e e e e e .
    . e e e e e d 3 3 d e e e e e .
    . e e e e e d d d d e e e e e .
    . e e e e e e 1 1 e e e e e e .
    . e d d d e e e e e e d d d e .
    . e d d d e e e e e e d d d e .
    c c c c c c c c c c c c c c c c
    c f f f f f f f f f f f f f f c
    c f f f f f f f f f f f f f f c
    . c f f f f f f f f f f f f c .
    . . c c c c c c c c c c c c . .
    `, SpriteKind.Player)
mol.setPosition(randint(10, 150), randint(10, 110))
let hamer = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . f f f f f f f f f f f f . .
    . f 2 3 3 2 2 2 2 2 2 2 2 2 f .
    . f 2 3 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . f 2 2 2 2 2 2 2 2 2 2 2 2 f .
    . . f f f f f f f f f f f f . .
    . . . . . . f e e f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f e 4 f . . . . . .
    . . . . . . f f f f . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(hamer)
hamer.setStayInScreen(true)
info.setScore(0)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (hamer.overlapsWith(mol)) {
        info.changeScoreBy(1)
        mol.setPosition(randint(10, 150), randint(10, 110))
    }
})
game.onUpdateInterval(1000, function () {
    mol.setPosition(randint(10, 150), randint(10, 110))
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Loop met de pijltjes naar de mol. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. 🔨

Hoeveel mollen mep jij in 30 seconden? Speel nog een keer: verbreek je je **eigen record**?

## Klaar! @showdialog

Mep! Je hebt een **knop-blok** gemaakt, en een **als ... dan**. Zo kan je spel kiezen wat er gebeurt. 🌟

🔑 **Geheime code: MOLSHOOP**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de mol **sneller**: zet de **1000** op **700**.
2. Laat de mol **Au!** zeggen als je hem raakt. Zoek het blok ``||sprites:mySprite zeg :)||``.
3. Geef een **straf**: krijg je **-1** punt als je mist? Klik op het plusje van ``||logic:als dan||`` voor een **anders**.
