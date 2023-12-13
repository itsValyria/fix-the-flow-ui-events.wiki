# 📅 11-12-2023 | Button 1 | Frontend

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS een transition van 300ms aan te roepen zodat de verandering geleidelijk plaatsvind. Verder heb ik aan de animation class een ```border-right``` en ```border``` bottom toegevoegd, zodat de button echt naar het **front** komt. Badum tss 🥁!

```css
a:nth-of-type(1) {
  transition: 300ms ease-in-out;
}

.animation__frontend {
  border-right: 8px solid var(--highlight-primary);
  border-bottom: 6px solid var(--highlight-primary);
}
```

```js
const frontendInteraction = document.querySelector('a:nth-of-type(1)');

frontendInteraction.addEventListener('click', frontendHandler);

function frontendHandler() {
  frontendInteraction.classList.toggle('animation__frontend');
}

```

# 📅 11-12-2023 | Button 2 | Design

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS een keyframe animation genaamd stripes aan te roepen. Die laat regenboog kleuren in-faden. Hiervoor gebruik ik een linear gradient. Ook gebruik ik een ```background-clip``` door de regenboog alleen te clippen op de tekst, niet op de hele button.

```css
@keyframes stripes {
  to {
    background-size:0% 100%;
  }
}

a:nth-of-type(2) {
  background-size: 100% 100%;
}

.animation__design {
  animation: stripes 2s linear 1;
  background-image: linear-gradient(to left, violet, indigo, blue, green, yellow, orange, red);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

```js
const designInteraction = document.querySelector('a:nth-of-type(2)');

designInteraction.addEventListener('click', designHandler);

function designHandler() {
  designInteraction.classList.toggle('animation__design');
}
```

# 📅 11-12-2023 | Button 3 | & (Ampersand)

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS een ```transform: rotate(360deg)``` toe te voegen. Hierdoor draait de button een compleet rondje, namelijk 360 graden! Ook zit hier een 300ms timer op zodat het niet instant gebeurt, maar je hem echt een rondje ziet draaien.

```css
/* & or Ampersand (3) */

a:nth-of-type(3) {
  transition: 300ms ease-in-out;
}

.animation__ampersand {
  transform: rotate(360deg);
}
```

```js
const ampersandInteraction = document.querySelector('a:nth-of-type(3)');


ampersandInteraction.addEventListener('click', ampersandHandler);

function ampersandHandler() {
  ampersandInteraction.classList.toggle('animation__ampersand');
}
```

# 📅 11-12-2023 | Button 4 | Development

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS de bounce animation aan te roepen. Die maakt gebruik van een ```transform: translateY``` om de button op de Y-as (verticaal) omhoog en naar beneden te laten jumpen.

```css
@keyframes bounce {
  0%, 100% {
    transform: translateY(-25%);
    animation-timing-function: cubic-bezier(0.8, 0, 1, 1);
  }
  50% {
    transform: translateY(0);
    animation-timing-function: cubic-bezier(0, 0, 0.2, 1);
  }
}

.animation__development {
  animation: bounce 300ms 5;
}
```

```js
const developmentInteraction = document.querySelector('a:nth-of-type(4)');

developmentInteraction.addEventListener('click', developmentHandler);

function developmentHandler() {
  developmentInteraction.classList.toggle('animation__development');
}
```

# 📅 12-12-2023 | Button 5 | Sprint 5

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt. Door middel van een setTimeout word deze vlass vijf seconden weer verwijderd.

De animation doe ik door in de CSS een ping animation te gebruiken die werkt met scale en opacity. Hierdoor ontstaat er een soort radio ping effect die langzaam wegvaagt. Dit gebeurt 5 keer zoals aangegeven in de animation, omdat het sprint **5** is!

```css
@keyframes ping {
  75%, 100% {
    transform: scale(2);
    opacity: 0;
  }
}

.animation__sprint-five {
  animation: ping 1s cubic-bezier(0, 0, 0.2, 1) 5;
}
```

```js
const sprintFiveInteraction = document.querySelector('a:nth-of-type(5)');

sprintFiveInteraction.addEventListener('click', sprintFiveHandler);

function sprintFiveHandler() {
  sprintFiveInteraction.classList.add('animation__sprint-five');
  setTimeout(function(){
    sprintFiveInteraction.classList.remove('animation__sprint-five');
},5000); 
}
```

# 📅 12-12-2023 | Button 6 | Fix

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS gebruik te maken van een ```transform: scale``` zodat de pleister van groot naar klein (of andersom) aan komt gevlogen. Ook gebruik ik hier ```visibility: unset``` en ```visibility: hidden``` omdat de display property problemen gaf. Ik weet nog niet waar dit mee te maken had.

```css
.animation__fix img {
  visibility: unset;
  transform: scale(1);
  opacity: 1;
}

a:nth-of-type(6) {
  position: relative;
}

.fix__pleister {
  width: 32px;
  transform: scale(6);
  position: absolute;
  top: 0;
  right: 0;
  transition: 150ms ease-in;
  visibility: hidden;
  opacity: 0;
}
```

```js
const fixInteraction = document.querySelector('a:nth-of-type(6)');

fixInteraction.addEventListener('click', fixHandler);

function fixHandler() {
  fixInteraction.classList.toggle('animation__fix');
}
```

# 📅 11-12-2023 | Button 7 | The

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS gebruik te maken van een ```display: none``` en een ```display: inline-flex```. Op deze manier komt het kopje thee erbij wanneer de JavaScript functie uitgevoerd wordt.

```css
a:nth-of-type(7) {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  width: max-content;
  vertical-align: middle;
}


.kopje-thee {
  display: none;
  position: relative;
  top: -3px;
}
```

```js
const theInteraction = document.querySelector('a:nth-of-type(7)');
const kopjeThee = document.querySelector('.kopje-thee');

theInteraction.addEventListener('click', theHandler);

function theHandler() {
  kopjeThee.classList.toggle('active');
}
```

# 📅 12-12-2023 | Button 8 | Flow

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS een keyframe animation te gebruiken die de opacity van ```0.2``` naar ```1``` en weeer naar ```0.2``` laat gaan. Dit doet hij vier keer één seconde, zoals aangegeven in de animation property.

```css
@keyframes opacity{
  0%{
      color:rgba(255,255,255,0.2);
  }
  50%{
      color: rgba(255,255,255,1);             
  }
  100%{
      color:rgba(255,255,255,0.2);
  }
}

.animation__flow {
  animation: opacity 1s 4;
}
```

```js
const flowInteraction = document.querySelector('a:nth-of-type(8)');

flowInteraction.addEventListener('click', flowHandler);

function flowHandler() {
  flowInteraction.classList.toggle('animation__flow');
}
```

# 📅 11-12-2023 | Button 9 | User

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de ene class verwijderd wordt, en de andere class toegevoegd waardoor er een soort wissel volgt.

De interactie doe ik door in de CSS ```display: none``` en ```display: block``` te gebruiken.

```css
.emoji {
  display: none;
}

.active {
  display: block;
}

.hidden {
  display: none;
}```

```js
const userInteraction = document.querySelector('a:nth-of-type(9)');
const emoji = document.querySelector('.emoji');
const text = document.querySelector('.text');

userInteraction.addEventListener('click', userHandler);

function userHandler() {
  emoji.classList.toggle('active');
  text.classList.toggle('hidden');
}
```

# 📅 11-12-2023 | Button 10 | Interface

Hier gebruik ik JavaScript om de button te selecteren, daarna voeg ik een eventListener toe die luistert naar een 'click' en bij een click voert hij de Handler functie uit. Deze functie zorgt ervoor dat de class met de animation toegevoegd wordt.

De animation doe ik door in de CSS een ```transition``` van 300ms toe te voegen, en een ```transform: scale``` die ervoor zorgt dat de button horizontaal flipt.

```css
a:nth-of-type(10) {
  transition: 300ms ease-in-out;
}

.animation__interface {
  transform: scale(-1, 1);
}
```

```js
const interactionInterface = document.querySelector('a:nth-of-type(10)');

interactionInterface.addEventListener('click', interfaceHandler);

function interfaceHandler() {
  interactionInterface.classList.toggle('animation__interface');
}
```

# 📅 13-12-2023 | Button 11 | BONUS!

Bij het wachten op de checkpoint verveelde ik me, dusss...

Door alle interactions toe te voegen aan de function ```codeHandler``` gaan alle knoppen af als je op het knopje code drukt. Sommige regels heb ik van toggle aan moeten passen naar add en remove met een setTimeout, zodat daarna de buttons wel weer terug gaan naar 'normaal' ;p

```js
// Code: Absolute Chaos! No return.

const interactionCode = document.querySelector('a:nth-of-type(20)');

interactionCode.addEventListener('click', codeHandler);

function codeHandler() {
  interaction.classList.toggle('jump');
  frontendInteraction.classList.toggle('animation__frontend');
  designInteraction.classList.add('animation__design');
  ampersandInteraction.classList.toggle('animation__ampersand');
  developmentInteraction.classList.toggle('animation__development');
  sprintFiveInteraction.classList.add('animation__sprint-five');
  kopjeThee.classList.add('active');
  fixInteraction.classList.add('animation__fix');
  flowInteraction.classList.toggle('animation__flow');
  emoji.classList.add('active');
  text.classList.add('hidden');
  interactionInterface.classList.toggle('animation__interface');

  setTimeout(function(){
    designInteraction.classList.remove('animation__design');
    sprintFiveInteraction.classList.remove('animation__sprint-five');
    fixInteraction.classList.remove('animation__fix');
    kopjeThee.classList.remove('active');
    emoji.classList.remove('active');
    text.classList.remove('hidden');
},5000); 
}
```