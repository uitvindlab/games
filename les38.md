# Les 38: Knoppen en een klein scherm

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

Op een echte spelcomputer heb je maar een paar knoppen: een **kruis**, **A**, **B** en **MENU**. En een **klein** schermpje. 🎮

Vandaag maak je **Ruimteschild**: een spel dat die knoppen **slim** gebruikt, en dat ook op een klein scherm goed te zien is.
- **A** = schieten. **Vasthouden** = steeds blijven schieten!
- **B vasthouden** = een **schild**. Maar met je schild ben je wel **langzaam**...

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 💡 Tips voor een klein scherm @showdialog

Het scherm van een spelcomputer is **160 bij 120** puntjes. Net zoveel als op je computer, maar dan **veel kleiner**: zo groot als een luciferdoosje! 📱

Daarom:
- 🌑 Gebruik een **donkere** achtergrond met **felle** sprites. Of andersom. Dan zie je alles goed.
- 🔍 Maak sprites niet te **klein**. Ongeveer **16 puntjes** is fijn.
- ✏️ Houd teksten **kort**. Lange zinnen passen niet op het scherm.
- 🧹 Ruim sprites op die je niet meer nodig hebt. Projectielen doen dat **vanzelf** als ze van het scherm vliegen.

## 🧩 Nu: je schip en stenen @showdialog

**Wat:** Een schip dat met het **kruis** beweegt, en vallende stenen die je moet ontwijken.

## Een donkere ruimte

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||`` en kies **zwart**.

```blocks
scene.setBackgroundColor(15)
```

Zwart is goed voor een klein scherm: felle kleuren springen er meteen uit. ✨

## Je schip

Sleep ``||variables:stel mySprite in op maak soort sprite||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Maak een **nieuwe variabele**: **schip**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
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

## Teken je schip

Klik op het **grijze vakje**. Teken een schip met **felle** kleuren, zo groot als het vakje (16 bij 16). Klik op **Klaar**. 🚀

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
```

## Onderaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schip**. Typ **80** en **100**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
```

## Het kruis

Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schip**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
```

Op een spelcomputer is dit het **kruis**: de vier knoppen voor omhoog, omlaag, links en rechts. ✚

## In beeld

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **schip**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
```

## Drie levens

Sleep ``||info:zet leven op 3||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

**Helaas!** is kort en duidelijk: dat past goed op een klein scherm.

## Steeds een steen

Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **800**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
})
```

## Een steen

Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` uit ``||sprites:Sprites||`` **in** het nieuwe blok. Maak een **nieuwe variabele**: **steen**.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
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

## Teken een steen

Klik op het **grijze vakje** in het steen-blok. Teken een **grijze** steen met een **donkere rand**. Klik op **Klaar**.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 50, 50)
})
```

Een donkere rand maakt de steen beter te zien, ook op een klein scherm.

## Naar beneden

Typ in het steen-blok **0** bij vx en **50** bij vy.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
})
```

## Overal

Sleep ``||sprites:stel mySprite x in op 0||`` eronder. Kies **steen**. Zet er ``||math:kies willekeurig 10 tot 150||`` op.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
})
```

## Een vijand

Sleep ``||sprites:stel mySprite in op soort Player||`` eronder. Kies **steen** en **Enemy**.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
```

## Geraakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Weg met de steen

Sleep ``||sprites:vernietig mySprite||`` erin. Sleep **otherSprite** op **mySprite**.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Au!

Sleep ``||info:verander leven met -1||`` eronder.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Probeer het

Bestuur je schip met de **pijltjes**. Kun je de stenen **ontwijken**?

## 🧩 Nu: knop A @showdialog

**Wat:** Met **A** schiet je een laser. Houd je A **ingedrukt**, dan blijf je schieten.

**Waarom:** **A** is de **belangrijkste** knop. Hij zit precies onder je duim. Gebruik hem voor het **belangrijkste** in je spel: hier is dat schieten.

## Knop A

Sleep ``||controller:op A knop ingedrukt||`` uit ``||controller:Controller||`` naar een **lege plek**.

```blocks
let steen: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Een laser

Sleep ``||sprites:stel projectile in op projectiel van mySprite met vx vy||`` erin. Kies **schip**. Maak een **nieuwe variabele**: **laser**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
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
        `, schip, 50, 50)
})
```

## Teken de laser

Klik op het **grijze vakje** en teken een **geel** streepje. Klik op **Klaar**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 50, 50)
})
```

Geel op zwart: dat zie je zelfs op een **heel klein** scherm. 💛

## Omhoog

Typ bij **vx** een **0** en bij **vy** **-150**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Raak!

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies **Projectile** en **Enemy**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Laser op

Sleep ``||sprites:vernietig mySprite||`` erin. Sleep **sprite** op **mySprite**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
})
```

## Steen kapot

Sleep nog een ``||sprites:vernietig mySprite||`` eronder. Sleep **otherSprite** op **mySprite**. Klik op het **plusje**, kies **uiteenvallen** en typ **200**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
})
```

## Een punt

Sleep ``||info:verander score met 1||`` eronder.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
```

## Blijf schieten

Sleep nog een ``||controller:op A knop ingedrukt||`` naar een **lege plek**. Klik op **ingedrukt** en kies **Herhaal**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
})
```

**Herhaal** betekent: zolang je de knop **vasthoudt**, gebeurt het steeds opnieuw. Fijn voor je duim! 👍

## Nog een laser

Klik met de **rechter muisknop** op het laser-blok in het eerste A-blok. Kies **Dupliceren**, en zet de kopie **in** het Herhaal-blok.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
```

## Probeer het

Druk op de **spatiebalk** (dat is **A**). Houd hem dan eens **vast**. Blijf je schieten? 🔫

## 🧩 Nu: knop B @showdialog

**Wat:** Zolang je **B** vasthoudt, heb je een **schild**. Een steen doet je dan geen pijn: je krijgt zelfs een punt! Maar met je schild ben je wel **langzaam**.

**Waarom:** **B** is de **tweede** knop. Goed voor iets **extra's**. En omdat het schild ook iets **kost** (je bent langzaam), moet je slim kiezen wanneer je het gebruikt.

## B ingedrukt

Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek**. Klik op **A** en kies **B**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Schild aan

Sleep ``||sprites:zet mySprite afbeelding op||`` erin. Kies **schip**. Teken je schip **met een lichtblauwe ring** eromheen.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
})
```

**Tip:** klik in het plaatje op **Mijn materialen** en kies je schip. Dan hoef je alleen de ring te tekenen.

## Langzaam

Sleep ``||controller:verplaats mySprite met knoppen||`` eronder. Kies **schip**. Klik op het **plusje** en typ **40** en **40**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
```

## B losgelaten

Sleep nog een ``||controller:op A knop ingedrukt||`` naar een **lege plek**. Kies **B**, klik op **ingedrukt** en kies **losgelaten**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
})
```

## Schild uit

Sleep ``||sprites:zet mySprite afbeelding op||`` erin. Kies **schip** en kies je **gewone** schip bij **Mijn materialen**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
})
```

## Weer snel

Sleep ``||controller:verplaats mySprite met knoppen||`` eronder. Kies **schip**, klik op het **plusje** en typ **100** en **100**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
```

## Is het schild aan?

Ga naar het overlap-blok van **Player** en **Enemy**. Sleep ``||logic:als waar dan||`` **onder** het vernietig-blok.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (true) {
    }
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
```

## B vastgehouden?

Sleep ``||controller:als A knop ingedrukt||`` uit ``||controller:Controller||`` op **waar**. Kies **B**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
    }
    info.changeLifeBy(-1)
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
```

Dit blok vraagt: wordt **B** op dit moment **vastgehouden**? Dat is **waar** of **niet waar**.

## Anders: au!

Klik op het **plusje** onderaan het als-blok, zodat er **anders** bij komt. Sleep ``||info:verander leven met -1||`` **in** het **anders**-deel.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
    } else {
        info.changeLifeBy(-1)
    }
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
```

Zonder schild ben je dus nog steeds een leven kwijt.

## Met schild: een punt

Sleep ``||info:verander score met 1||`` **in** het **als**-deel, boven **anders**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
        info.changeScoreBy(1)
    } else {
        info.changeLifeBy(-1)
    }
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
```

**Wat staat er nu?** _Als B vastgehouden wordt, dan een punt. Anders een leven eraf._ 🛡️

## Probeer het

Houd **B** vast (dat is de **Enter**-toets, of klik op **B**). Zie je je schild? Ben je langzaam? Vlieg eens tegen een steen!

## 💡 En de knop MENU? @showdialog

Op elke spelcomputer zit ook een knop **MENU**. Die is van de **spelcomputer zelf**. Hij opent het **pauzemenu**: daar zet je bijvoorbeeld het **geluid** harder of zachter. Op een echte spelcomputer kun je er ook het scherm **feller** maken. ⏸️

**Tip:** gebruik MENU dus **niet** in je eigen spel. Spelers verwachten dat ze er altijd mee kunnen **pauzeren**.

## Probeer MENU

Klik op de knop **Menu** van de spelcomputer op het scherm. Zie je het **pauzemenu**? Je spel staat nu stil.

De knoppen in het menu zijn in het Engels. **VOLUME UP** betekent: geluid **harder**. **VOLUME DOWN**: geluid **zachter**. Druk op **B** of **Menu** om verder te spelen.

## 🧩 Nu: uitleg en winnen @showdialog

**Wat:** Aan het begin zie je welke knop wat doet. Bij **40** punten win je.

**Waarom:** Iemand die jouw spelcomputer pakt, weet niet welke knoppen hij moet gebruiken. Vertel het hem!

## Uitleg

Sleep ``||game:splash||`` uit ``||game:Spel||`` **onderaan** in ``||loops:bij opstarten||``. Typ **A = schieten**. Klik op het **plusje** en typ **B vasthouden = schild**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.splash("A = schieten", "B vasthouden = schild")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
        info.changeScoreBy(1)
    } else {
        info.changeLifeBy(-1)
    }
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
```

**splash** is Engels voor een **startscherm**. Kort en duidelijk, zodat het op het kleine scherm past!

## Bij 40 punten

Sleep ``||info:op score 100||`` uit ``||info:Info||`` naar een **lege plek**. Typ **40**.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.splash("A = schieten", "B vasthouden = schild")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
        info.changeScoreBy(1)
    } else {
        info.changeLifeBy(-1)
    }
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
info.onScore(40, function () {
})
```

## Winnen

Sleep ``||game:game over WIN||`` erin.

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.splash("A = schieten", "B vasthouden = schild")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
        info.changeScoreBy(1)
    } else {
        info.changeLifeBy(-1)
    }
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
info.onScore(40, function () {
    game.gameOver(true)
})
```

## Jouw tekst als je wint

Klik met de **rechter muisknop** op het blok ``||game:gebruik bericht Helaas! voor VERLIES||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Klik op **VERLIES** zodat er **WIN** staat, en typ **Gewonnen!**

```blocks
let steen: Sprite = null
let laser: Sprite = null
scene.setBackgroundColor(15)
let schip = sprites.create(img`
    . . . . . . . f f . . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . . f 9 9 f . . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . . f 9 1 1 9 f . . . . .
    . . . . f 8 9 1 1 9 8 f . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f 8 8 8 8 8 8 8 8 f . . .
    . . f 8 8 2 8 8 8 8 2 8 8 f . .
    . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
    f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
    f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
    . f f . . f 8 8 8 8 f . . f f .
    . . . . . f 4 5 5 4 f . . . . .
    . . . . . . f 4 5 f . . . . . .
    . . . . . . . f f . . . . . . .
    `, SpriteKind.Player)
schip.setPosition(80, 100)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.splash("A = schieten", "B vasthouden = schild")
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(800, function () {
    steen = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 0, 50)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    if (controller.B.isPressed()) {
        info.changeScoreBy(1)
    } else {
        info.changeLifeBy(-1)
    }
})
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
controller.A.onEvent(ControllerButtonEvent.Repeated, function () {
    laser = sprites.createProjectileFromSprite(img`
        5 5
        5 5
        4 4
        4 4
        `, schip, 0, -150)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    schip.setImage(img`
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        . 9 9 . . . f 9 9 f . . . 9 9 .
        9 . . . . . f 9 9 f . . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . . f 9 1 1 9 f . . . . 9
        9 . . . f 8 9 1 1 9 8 f . . . 9
        9 . . . f 8 8 8 8 8 8 f . . . 9
        9 . . f 8 8 8 8 8 8 8 8 f . . 9
        9 . f 8 8 2 8 8 8 8 2 8 8 f . 9
        9 f 8 8 8 2 2 8 8 2 2 8 8 8 f 9
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f 9
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        9 f f . . f 8 8 8 8 f . . f f 9
        9 . . . . f 4 5 5 4 f . . . . 9
        . 9 9 . . . f 4 5 f . . . 9 9 .
        . . 9 9 9 9 9 f f 9 9 9 9 9 . .
        `)
    controller.moveSprite(schip, 40, 40)
})
controller.B.onEvent(ControllerButtonEvent.Released, function () {
    schip.setImage(img`
        . . . . . . . f f . . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . . f 9 9 f . . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . . f 9 1 1 9 f . . . . .
        . . . . f 8 9 1 1 9 8 f . . . .
        . . . . f 8 8 8 8 8 8 f . . . .
        . . . f 8 8 8 8 8 8 8 8 f . . .
        . . f 8 8 2 8 8 8 8 2 8 8 f . .
        . f 8 8 8 2 2 8 8 2 2 8 8 8 f .
        f 8 8 8 8 8 8 8 8 8 8 8 8 8 f .
        f 8 8 f f 8 8 8 8 8 8 f f 8 8 f
        . f f . . f 8 8 8 8 f . . f f .
        . . . . . f 4 5 5 4 f . . . . .
        . . . . . . f 4 5 f . . . . . .
        . . . . . . . f f . . . . . . .
        `)
    controller.moveSprite(schip, 100, 100)
})
info.onScore(40, function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. ✏️

## Speel!

Druk op **A** om te beginnen. Bestuur je schip met de **pijltjes**. Schiet met **A** (vasthouden mag!) en gebruik je **schild** met **B**. Haal je **40** punten? 🚀🛡️

Heb je een spelcomputer? Zet je spel erop, zoals in **les 37**!

## Klaar! @showdialog

Knap! Jouw spel gebruikt de knoppen **slim**: **A** voor het belangrijkste, **B** voor iets extra's, en **MENU** laat je met rust. En het is goed te zien op een **klein scherm**. 🎮🌟

🔑 **Geheime code: KNOPPENKONING**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat het schild maar **3 seconden** werken. Zoek hoe je dat met een **variabele** kunt doen.
2. Maak de stenen in **verschillende kleuren**. Welke zie je het best op een klein scherm?
3. Bedenk een spel waarin **A** springen is en **B** rennen.
