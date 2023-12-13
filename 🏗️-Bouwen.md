# 📅 11-12-2023 | Button 1 | Frontend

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

# 📅 11-12-2023 | Button 5 | Sprint 5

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

# 📅 11-12-2023 | Button 6 | Fix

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

# 📅 11-12-2023 | Button 8 | Flow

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
