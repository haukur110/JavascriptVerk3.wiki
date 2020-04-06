## Breytti klukkuni þannig hún telur líka daganna.<br/>
`<!DOCTYPE html>`<br/>
`<html lang="en">`<br/>
`<head>`<br/>
  `<meta charset="UTF-8">`<br/>
  `<title>JS + CSS Clock</title>`<br/>
`</head>`<br/>
`<body>`<br/>


    `<div class="clock">`
      `<div class="clock-face">`
        `<div class="hand hour-hand"></div>`
        `<div class="hand min-hand"></div>`
        `<div class="hand second-hand"></div>`
        `<div class="hand day-hand"></div>`
      `</div>`
    `</div>`


  `<style>`<br/>
    `html {`<br/>
      `background: #018DED url(https://unsplash.it/1500/1000?image=881&blur=5);`<br/>
      `background-size: cover;`<br/>
      `font-family: 'helvetica neue';`<br/>
      `text-align: center;`<br/>
      `font-size: 10px;`<br/>
    `}`<br/>

    `body {`
      `margin: 0;`
      `font-size: 2rem;`
      `display: flex;`
      `flex: 1;`
      `min-height: 100vh;`
      `align-items: center;`
    `}`

    `.clock {`
      `width: 30rem;`
      `height: 30rem;`
      `border: 20px solid white;`
      `border-radius: 50%;`
      `margin: 50px auto;`
      `position: relative;`
      `padding: 2rem;`
      `box-shadow:`
        `0 0 0 4px rgba(0,0,0,0.1),`
        `inset 0 0 0 3px #EFEFEF,`
        `inset 0 0 10px black,`
        `0 0 10px rgba(0,0,0,0.2);`
    `}`

    `.clock-face {`
      `position: relative;`
      `width: 100%;`
      `height: 100%;`
      `transform: translateY(-3px); /* account for the height of the clock hands */`
    `}`

    `.hand {`
      `width: 50%;`
      `height: 6px;`
      `background: black;`
      `position: absolute;`
      `top: 50%;`
      `transform-origin: 100%;`
      `transform: rotate(90deg);`
      `transition: all 0.05s;`
      `transition-timing-function: cubic-bezier(0.1, 2.7, 0.58, 1);`
    `}`<br/>
`</style>`<br/>

`<script>`<br/>
  `const secondHand = document.querySelector('.second-hand');`<br/>
  `const minsHand = document.querySelector('.min-hand');`<br/>
  `const hourHand = document.querySelector('.hour-hand');`<br/>
  `const dayHand = document.querySelector('.day-hand')`<br/>

  `function setDate() {`<br/>
    `const now = new Date();`<br/>

    `const seconds = now.getSeconds();`<br/>
    `const secondsDegrees = ((seconds / 60) * 360) + 90;`<br/>
    `secondHand.style.transform = `rotate(${secondsDegrees}deg)`;`<br/>

    `const mins = now.getMinutes();`<br/>
    `const minsDegrees = ((mins / 60) * 360) + 90;`<br/>
    `minsHand.style.transform = `rotate(${minsDegrees}deg)`;`<br/>

    `const hour = now.getHours();`
    `const hourDegrees = ((hour / 12) * 360) + 90;`
    `hourHand.style.transform = `rotate(${hourDegrees}deg)`;`

    `const day = now.getDay(); `
    `const dayDegrees = ((day / 365) * 360) + 90;`
    `dayHand.style.transform = `rotate(${dayDegrees}deg)`;`
  `}`

  `setInterval(setDate, 1000);`

  `setDate();`

`</script>`
`</body>`
`</html>`
