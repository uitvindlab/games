# Les 37: Meer uit je spelcomputer

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

Heb je al een spel op je **echte** spelcomputer gezet? Vandaag haal je er **meer** uit: je spelcomputer gaat **trillen** als je geraakt wordt. En je ontdekt het **menu** en de **batterijen**. 🎮

Nog nooit een spel op je spelcomputer gezet? Kijk dan eerst samen met een volwassene op **uitvindlab.nl/games/spelcomputer**.

## 🧰 Wat heb je nodig? @showdialog

- 🎮 Een **spelcomputer** voor MakeCode Arcade, met **nieuwe** batterijen.
- 🔌 Een **USB-kabel** die **data** kan doorgeven.
- 💻 Een **computer** met een USB-poort.

Trillen kan alleen als er een **trilmotor** in je spelcomputer zit, zoals bij de **Kitronik ARCADE** en de **ARCADE Max**. Heeft jouw spelcomputer er geen? Dan werkt je spel gewoon, maar voel je niks.

## Het spel staat klaar

In het werkveld staat het spel **Ruimtestenen** uit les 36, nu in **blokken**. Speel het even op de spelcomputer op het scherm. Ontwijk de stenen met de **pijltjes**! 🚀

## 🧩 Nu: een startscherm @showdialog

**Wat:** Een **startscherm** met de naam van je spel. Het spel begint pas als je op **A** drukt.

**Waarom:** Op een echte spelcomputer start je spel **meteen** als je hem aanzet. Met een startscherm heb je even tijd om de spelcomputer goed vast te pakken.

## Een startscherm

Klik op ``||game:Spel||``. Sleep ``||game:splash||`` **onderaan** in ``||loops:bij opstarten||``. Typ **Ruimtestenen**. Klik op het **plusje** en typ op de tweede regel **Druk op A**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
game.splash("Ruimtestenen", "Druk op A")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
    game.gameOver(true)
})
```

**splash** is Engels voor een **startscherm**. Probeer het: druk op de **spatiebalk** (A) om te beginnen.

## 🧩 Nu: trillen @showdialog

**Wat:** Je spelcomputer **trilt** als een steen je raakt.

**Waarom:** Zo **voel** je wat er in je spel gebeurt. Echte spelcomputers doen dat ook! 📳

## Au, dat voel je

Klik op ``||controller:Controller||``. Sleep ``||controller:vibrate||`` in het blok ``||sprites:op sprite van type Player overlapt met otherSprite van type Enemy||``, **onder** het blok dat het scherm laat schudden. Typ **200**.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
game.splash("Ruimtestenen", "Druk op A")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
    controller.vibrate(200)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
    game.gameOver(true)
})
```

**vibrate** is Engels voor **trillen**. **200** betekent: **200 milliseconden** trillen. Dat is een **vijfde** seconde: kort, maar je voelt het goed.

## 💡 Een slim trucje @showdialog

Er is één probleem. Raakt de **laatste** steen je, dan is het **game over**. Begint je spelcomputer dan net te trillen, dan **stopt** hij niet meer, tot je op een knop drukt! 📳📳📳

Daarom tril je alleen als je **nog levens over hebt**.

## Alleen met levens over

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan||`` om het blok ``||controller:vibrate||`` heen. Zet er ``||logic:0 > 0||`` in. Zet ``||info:leven||`` links en laat **0** rechts staan.

```blocks
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
game.splash("Ruimtestenen", "Druk op A")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
    if (info.life() > 0) {
        controller.vibrate(200)
    }
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
    game.gameOver(true)
})
```

Nu trilt hij alleen als je **leven** groter is dan **0**. Bij je laatste leven is het meteen game over, zonder trillen.

## Op het scherm voel je niks

Speel je spel op het scherm en laat je raken. Merk je dat er **niks** trilt? Klopt! De spelcomputer op het scherm heeft geen trilmotor. Je echte spelcomputer wel. 😉

## Op je spelcomputer

Zet je spel nu op je echte spelcomputer, net als altijd:

1. Klik op **Downloaden**.
2. Steek de kabel in je spelcomputer en druk op **reset**.
3. **Sleep** het **.uf2-bestand** naar de USB-stick van je spelcomputer.

Weet je niet meer hoe het moet? Op **uitvindlab.nl/games/spelcomputer** staat het stap voor stap, ook per spelcomputer.

## Voel het!

Haal de kabel eruit, druk op **A** en laat je raken door een steen. Voel je je spelcomputer **trillen**? 📳

Raakt de laatste steen je? Dan is het game over, en trilt hij niet. Klopt dat? 🏆

## 💡 Het menu van je spelcomputer @showdialog

Druk tijdens het spelen op de knop **MENU** van je echte spelcomputer. Je spel staat stil en je ziet het **pauzemenu**. Het is in het Engels:

- 🔊 **VOLUME UP** en **VOLUME DOWN**: geluid **harder** en **zachter**.
- 💡 **BRIGHTNESS UP** en **BRIGHTNESS DOWN**: het scherm **feller** en **donkerder**. Die zie je niet op het scherm, wel op veel echte spelcomputers.
- ❌ **CLOSE**: terug naar je spel.

Er staan nog meer knoppen in. **SLEEP** laat je spelcomputer slapen: het scherm gaat uit. Zet hem uit en weer aan om verder te spelen.

Kies met de **pijltjes** en druk op **A**.

## Probeer het menu

Druk op **MENU** op je spelcomputer. Maak het scherm een beetje **donkerder** met **BRIGHTNESS DOWN**. Kies dan **CLOSE** en speel verder.

Je spelcomputer **onthoudt** dit, ook voor je volgende spel. Te donker? Maak hem weer feller met **BRIGHTNESS UP**.

**Tip:** een donkerder scherm gebruikt minder stroom. Dan doen je batterijen **langer** mee. 🔋

## 🔋 Slim met batterijen @showdialog

Dit geldt voor spelcomputers met **AA-batterijen**, zoals de **Kitronik ARCADE**. Heeft jouw spelcomputer een **ingebouwde** batterij? Laad hem dan op met de USB-kabel.

- 🔋 Gebruik **gewone** (alkaline) AA-batterijen. Oplaadbare batterijen werken ook, maar dan is het scherm vaak minder fel.
- 😴 Wordt het scherm **donkerder** als je spelcomputer trilt of geluid maakt? Dan zijn je batterijen bijna leeg. Vraag een volwassene om **nieuwe**.
- 🔌 Zit de USB-kabel erin? Dan gebruikt je spelcomputer stroom van de **computer**, niet van de batterijen.
- ⏻ Klaar met spelen? Zet je spelcomputer **uit** met het schuifje.
- ♻️ Lege batterijen gooi je **niet** in de prullenbak. Ze gaan in de **batterijenbak**, bijvoorbeeld bij de supermarkt.

## 🔧 Lukt het niet? @showdialog

- 📳 **Blijft hij trillen?** Druk op een knop. Kijk of het blok ``||logic:als||`` om ``||controller:vibrate||`` heen zit.
- 📴 **Trilt er niks?** Heeft je spelcomputer wel een **trilmotor**? Kijk ook of je je **nieuwe** spel hebt gedownload, en zet er **nieuwe batterijen** in.
- 🔌 **Geen USB-stick op de computer?** Probeer een **andere kabel**. Veel kabels kunnen alleen opladen. Druk daarna weer op **reset**.
- 🎮 **Verkeerde spelcomputer gekozen?** Klik op de **drie puntjes** naast **Downloaden** en kies opnieuw **kies je hardware**.

## Klaar! @showdialog

Knap! Je spelcomputer **trilt** nu mee met je spel, en je weet hoe het **menu** en de **batterijen** werken. 🎮🌟

🔑 **Geheime code: SPELCOMPUTER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Probeer andere getallen bij ``||controller:vibrate||``: **50**, **500**. Hoe kort voelt nog goed?
2. Laat iemand je spel spelen op de spelcomputer. Schrikt hij van het trillen?
3. Doe ook **les 38**: daar leer je een spel te maken dat de knoppen **A**, **B** en **MENU** slim gebruikt.

```package
controller
```

```template
scene.setBackgroundColor(15)
let schip = sprites.create(sprites.space.spaceRedShip, SpriteKind.Player)
controller.moveSprite(schip)
schip.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(600, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 70)
    steen.x = randint(0, 160)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 300)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
info.onScore(30, function () {
    game.gameOver(true)
})
```
