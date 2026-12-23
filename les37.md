# Les 37: Je spel op een echte spelcomputer

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

Tot nu toe speelde je je spellen op de spelcomputer **op het scherm**. Vandaag zet je een spel op een **echte** spelcomputer die je in je hand houdt! 🎮

Er zijn veel spelcomputers voor MakeCode Arcade, bijvoorbeeld de **Kitronik ARCADE**, de **Meowbit** en de **PyBadge**.

⚠️ **Doe deze les samen met een volwassene**: je papa, mama, juf of meester.

## 🧰 Wat heb je nodig? @showdialog

- 🎮 Een **spelcomputer** voor MakeCode Arcade, met opgeladen batterij of nieuwe batterijen.
- 🔌 Een **USB-kabel** die **data** kan doorgeven. Sommige kabels kunnen alleen **opladen**. Daarmee lukt het niet!
- 💻 Een **computer** met een USB-poort.
- 🧑 Een **volwassene** die meekijkt.

## 🦺 Veilig werken @showdialog

- 🧑 Vraag een **volwassene** om mee te kijken als je de kabel insteekt en bestanden kopieert.
- 📁 Zet alleen spelbestanden op je spelcomputer die je **zelf** uit MakeCode Arcade hebt gedownload, of die van de **maker** van de spelcomputer komen. Andere bestanden kunnen je spelcomputer **kapot** maken.
- ⏳ Haal de kabel **niet** los terwijl er een bestand wordt gekopieerd.
- 🔋 Wordt de spelcomputer of de batterij **heet**? Haal dan meteen de kabel eruit en vertel het aan een volwassene.
- 🔌 Trek altijd aan de **stekker**, niet aan het snoer.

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

## 🧩 Nu: van computer naar spelcomputer @showdialog

Zo werkt het:
1. MakeCode maakt van je spel een **bestand**. De naam eindigt op **.uf2**.
2. Je zet de spelcomputer in de **kopieerstand**. Dan ziet je computer hem als een **USB-stick**.
3. Je **sleept** het bestand naar die USB-stick. Klaar!

## Kies je spelcomputer

Klik onderaan op de knop met de **drie puntjes** (•••), naast **Downloaden**. Kies **kies je hardware**.

Er gaat een venster open: **Kies uw hardware**. Klik op het plaatje van **jouw** spelcomputer.

Staat jouw spelcomputer er niet tussen? Kijk dan samen met een volwassene in de handleiding van je spelcomputer.

## Het bestand

Klik nu op de grote knop **Downloaden**. MakeCode maakt het **.uf2-bestand** van je spel. Je browser zet het meestal in de map **Downloads**.

Je ziet een venster: **Download voltooid**. Klik op **Klaar**. De knop **Nu koppelen** heb je niet nodig.

**Tip:** MakeCode onthoudt jouw spelcomputer. De volgende keer klik je meteen op **Downloaden**.

## Aansluiten

Zet je spelcomputer **aan**. Steek de **USB-kabel** in de spelcomputer en in de computer. 🔌

## De kopieerstand

Druk **één keer** op de **reset**-knop van je spelcomputer:

| Spelcomputer | Waar zit de **reset**-knop? |
|---|---|
| Kitronik ARCADE | aan de **voorkant**, **boven** het scherm |
| Kittenbot Meowbit | aan de **zijkant**, **rechtsboven** |
| Adafruit PyBadge / PyGamer | aan de **achterkant**, **linksboven** |
| BrainPad Arcade | aan de **voorkant**, **rechtsboven** |
| TinkerGen GameGo | aan de **voorkant**, **onderaan**, rechts van **Menu** |

Op het scherm van de spelcomputer verschijnt nu een **downloadscherm**. En op je computer verschijnt een nieuwe **USB-stick**. Bij de Kitronik ARCADE heet die **KIT-ARCD**, bij de PyBadge **BADGEBOOT**. Andere spelcomputers hebben een eigen naam.

Geen downloadscherm? Druk dan nog een keer op **reset**.

## Kopiëren

Open de map **Downloads**. Zoek het **.uf2-bestand** van je spel. **Sleep** het naar de nieuwe USB-stick.

Wacht even, en **haal de kabel er niet uit**. De spelcomputer start vanzelf opnieuw... en je spel begint! 🎉

Krijg je op de computer een melding dat de USB-stick **niet goed is uitgeworpen**? Dat geeft niks. De spelcomputer start opnieuw, en dan verdwijnt de USB-stick vanzelf.

## Speel!

Haal de kabel eruit en speel **Ruimtestenen** op je **echte** spelcomputer! Zie je het startscherm? Druk op **A**. 🚀

Hoe voelt het om je spel in je **hand** te houden?

## 🔧 Lukt het niet? @showdialog

- 🔌 **Geen USB-stick op de computer?** Probeer een **andere kabel**. Veel kabels kunnen alleen opladen. Druk daarna weer op **reset**.
- 🎮 **Verkeerde spelcomputer gekozen?** Klik op de **drie puntjes** naast **Downloaden** en kies opnieuw **kies je hardware**.
- 🙁 **Een droevig gezichtje met een getal?** Dan loopt je spel vast op de spelcomputer. Vaak zijn er dan **te veel sprites** tegelijk. Ruim sprites op die je niet meer nodig hebt.
- 🐱 **Een Meowbit die niks doet?** Soms moet eerst het **opstartprogramma** van de Meowbit worden vernieuwd. Vraag je volwassene om op de website van **Kittenbot** te kijken.

## 💡 Je eigen spellen @showdialog

Je kunt **elk** spel dat je in MakeCode Arcade maakt op je spelcomputer zetten. Ook je spellen uit de andere lessen!

Open je spel, klik op **Downloaden**, en doe dan hetzelfde: **reset**, **slepen**, **spelen**. 🔁

## Klaar! @showdialog

Knap! Je spel staat op een **echte spelcomputer**. Nu kun je het overal spelen, en aan iedereen laten zien! 🎮🌟

🔑 **Geheime code: SPELCOMPUTER**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Zet je **favoriete** spel uit een andere les op je spelcomputer.
2. Laat iemand je spel spelen op de spelcomputer. Snapt hij meteen welke knoppen hij moet gebruiken?
3. Doe ook **les 38**: daar leer je een spel te maken dat de knoppen **A**, **B** en **MENU** slim gebruikt.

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
