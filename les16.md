# Les 16: Muziekspeler

## Welkom! @showdialog

Hoi! Vandaag maak je een **muziekspeler**. 🎵

Druk op **A** en je hoort het begin van een liedje. Druk op **B** voor het volgende stukje. Met de **pijltjes** speel je losse noten, net als op een piano. 🎹

En bij elk liedje krijgt het scherm een **discokleur**!

**Tip:** zet het geluid van je computer aan, of doe een koptelefoon op.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een radio @showdialog

**Wat:** Je tekent een radio die midden op het scherm staat.

**Waarom:** Zo zie je meteen: dit is een muziekspeler!

In een spel heet een plaatje een **sprite** (zeg: sprajt). Je radio is een sprite.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** ``||loops:bij opstarten||``.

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

## Teken een radio

Klik op het **grijze vakje** in het blok. Teken een radio met twee luidsprekers, en klik op **Klaar**. 📻

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
```

**Tip:** een gitaar, een trommel of een zingende kat mag ook!

## 💡 Een knop-blok @showdialog

Een knop-blok is net een **deurbel**. 🔔 Er gebeurt pas iets als iemand **drukt**.

Het blok ``||controller:op A knop ingedrukt||`` wacht tot jij op **A** drukt. Dan doet het wat erin staat.

Op je toetsenbord is **A** de **spatiebalk** en **B** de **Enter**-toets.

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

**Let op:** dit blok zet je **niet** in bij opstarten. Het staat los, en wacht op jou.

## 💡 Muziek-blokken @showdialog

De blokken bij ``||music:Muziek||`` zijn nog half in het **Engels**. Geen zorgen, zo lees je ze: 🎵

**play** = speel. **melody** = melodie, een rijtje noten. **tempo** = hoe snel. **tot het klaar is** = eerst helemaal afspelen.

Een melodie is net een **liedje** op papier: welke noot eerst, welke daarna.

## Speel een melodie

Klik op ``||music:Muziek||``. Sleep ``||music:play melody at tempo 120 (bpm)||`` **in** het blok ``||controller:op A knop ingedrukt||``.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("C D E F G A B C5 ", 120), music.PlaybackMode.UntilDone)
})
```

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Hoor je een **toonladder**? Do, re, mi... 🎶

## 💡 Noten kiezen @showdialog

Klik op het plaatje met de **gekleurde streepjes**. Dan gaat de **melodie-editor** open. 🎹

Elke **kolom** (van links naar rechts) is één noot. Elke **rij** is een toon: **onderaan laag**, **bovenaan hoog**.

Klik op een vakje en je hoort de noot. Klik nog een keer, dan is hij weer weg. Een **lege kolom** is een rustje: even stil.

## Jouw liedje

Maak in de melodie-editor dit rijtje. Tel de rijen **van onder**: rij 1 is de onderste.

Kolom 1 tot 8: **rij 1, 2, 3, 1, 1, 2, 3, 1**. Klik daarna op **Klaar**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
```

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Herken je het? Het is het begin van een bekend liedje: _Vader Jacob_! 🎵

## 🧩 Nu: knop B @showdialog

**Wat:** Met knop **B** speel je het **volgende stukje** van het liedje.

**Waarom:** Een muziekspeler met één liedje is saai. Nu kun je kiezen!

## Een kopie voor B

Klik met de **rechter muisknop** op het blok ``||controller:op A knop ingedrukt||`` en kies **Dupliceren**. Klik in de kopie op **A** en kies **B**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
```

**Let op:** ziet de kopie er eerst **vaag** uit? Dat komt doordat er nu twee blokken voor knop A zijn. Kies je **B**, dan is het weer goed.

## Het tweede stukje

Open de melodie in het **B**-blok. Maak dit rijtje, en klik op **Klaar**:

Kolom 1 tot 8: **rij 3, 4, 5, leeg, 3, 4, 5, leeg**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
```

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Wacht tot het klaar is. Druk op **Enter**. Dat is knop **B**. Of klik op de knop **B** van de spelcomputer. Hoor je het liedje verder gaan?

## 🧩 Nu: disco! @showdialog

**Wat:** Bij elk liedje krijgt het scherm een **verrassingskleur**.

**Waarom:** Muziek is nog leuker met lichtjes, net als in een disco! 🪩

## Een kleur

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **bovenaan** in het blok ``||controller:op A knop ingedrukt||``, nog **boven** de melodie.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(0)
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
```

**Waarom bovenaan?** Dan verandert de kleur **meteen** als je drukt. En pas daarna klinkt de muziek.

## Een verrassingskleur

Klik op ``||math:Rekenen||``. Sleep ``||math:kies willekeurig 0 tot 10||`` op het **kleurenrondje**. Typ **1** en **14**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
```

**Wat doet dit blokje?** Elke kleur heeft een **nummer**. De computer kiest er **zelf** een, als een dobbelsteen. 🎲

## Ook bij B

Zet ook een ``||scene:zet achtergrondkleur op||`` met ``||math:kies willekeurig 1 tot 14||`` **bovenaan** in het blok ``||controller:op B knop ingedrukt||``.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
```

**Tip:** klik met de **rechter muisknop** op het kleur-blok en kies **Dupliceren**. Sleep de kopie naar het B-blok.

## Probeer het

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Krijgt het scherm een **andere kleur**? Druk op **Enter**. Dat is knop **B**. Of klik op de knop **B** van de spelcomputer. En nu? 🪩

## 🧩 Nu: een piano @showdialog

**Wat:** Met de pijltjes **links** en **rechts** speel je losse noten.

**Waarom:** Zo kun je zelf muziek maken, net als op een piano. 🎹

## Als je op links drukt

Sleep nog een ``||controller:op A knop ingedrukt||`` naar een **lege plek**. Klik op **A** en kies **links**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## 💡 Een toon @showdialog

Een **toon** is **één noot**. 🎵

In het blok staat **play toon Midden C voor 1/2 beat**. **Midden C** is de noot in het midden van een piano: **do**. **beat** betekent **tel**. Een **1/2 beat** is dus een halve tel: kort en snel.

## Speel een toon

Klik op ``||music:Muziek||``. Sleep ``||music:play toon Midden C voor 1/2 beat||`` **in** het blok ``||controller:op links knop ingedrukt||``.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
```

Druk op het pijltje naar **links**. Hoor je **do**?

## Een kopie voor rechts

Klik met de **rechter muisknop** op ``||controller:op links knop ingedrukt||`` en kies **Dupliceren**. Klik in de kopie op **links** en kies **rechts**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
```

## Een hogere toon

Klik in het **rechts**-blok op **Midden C**. Er gaat een **piano** open. Klik op de witte toets **G**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(392, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
```

**G** is **sol**. Die klinkt **hoger** dan do. Druk links, rechts, links, rechts. Wat een muziek! 🎶

## 🧩 Nu: een stopknop @showdialog

**Wat:** Met het pijltje **omlaag** zet je de muziek uit.

**Waarom:** Elke muziekspeler heeft een **stopknop**. ⏹️

## Als je op omlaag drukt

Sleep nog een ``||controller:op A knop ingedrukt||`` naar een **lege plek**. Klik op **A** en kies **omlaag**.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(392, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Stop!

Sleep ``||music:stop alle geluiden||`` uit ``||music:Muziek||`` **in** het blok ``||controller:op omlaag knop ingedrukt||``.

```blocks
let mySprite = sprites.create(img`
    . . . f f f f f f f f f f . . .
    . . . f . . . . . . . . f . . .
    f f f f f f f f f f f f f f f f
    f a a a a a a a a a a a a a a f
    f a a a 9 9 9 9 9 9 9 9 a a a f
    f a a a a a a a a a a a a a a f
    f a f f f f a a a a f f f f a f
    f a f c c f a 5 5 a f c c f a f
    f a f c c f a 5 5 a f c c f a f
    f a f f f f a a a a f f f f a f
    f a a a a a a a a a a a a a a f
    f f f f f f f f f f f f f f f f
    `, SpriteKind.Player)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("C D E C C D E C ", 120), music.PlaybackMode.UntilDone)
})
controller.B.onEvent(ControllerButtonEvent.Pressed, function () {
    scene.setBackgroundColor(randint(1, 14))
    music.play(music.stringPlayable("E F G - E F G - ", 120), music.PlaybackMode.UntilDone)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(262, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    music.play(music.tonePlayable(392, music.beat(BeatFraction.Half)), music.PlaybackMode.UntilDone)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    music.stopAllSounds()
})
```

**Wat doet dit blokje?** Het zet **alle** muziek meteen uit. Stilte! 🤫

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Speel je liedje met **A** en **B**. Speel losse noten met **links** en **rechts**. Stop met **omlaag**. 🎵📻

Kun je met links en rechts zelf een **nieuw liedje** maken?

## Klaar! @showdialog

Muziek! Je hebt een eigen **muziekspeler** gemaakt, met melodieën, losse noten en discokleuren. 🌟

🔑 **Geheime code: MUZIEKDOOS**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak je liedje **sneller**: zet het **tempo** van **120** op **200**.
2. Geef de pijltjes **omhoog** een eigen toon. Kies op de piano de **E** (mi).
3. Maak met **twee melodie-blokken** onder elkaar een **langer** liedje. Bedenk je eigen deuntje!
