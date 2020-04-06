## Breytti bara þannig maður þarf að halda inni bæði shift og control fyrir multi select.<br/>
`<!DOCTYPE html>`<br/>
`<html lang="en">`<br/>
`<head>`<br/>
  `<meta charset="UTF-8">`<br/>
  `<title>Hold Shift to Check Multiple Checkboxes</title>`<br/>
`</head>`<br/>
`<body>`<br/>
  `<style>`<br/>

    `html {`
      `font-family: sans-serif;`
      `background: #ffc600;`
    `}`

    `.inbox {`
      `max-width: 400px;`
      `margin: 50px auto;`
      `background: white;`
      `border-radius: 5px;`
      `box-shadow: 10px 10px 0 rgba(0,0,0,0.1);`
    `}`

    `.item {`
      `display: flex;`
      `align-items: center;`
      `border-bottom: 1px solid #F1F1F1;`
    `}`

    `.item:last-child {`
      `border-bottom: 0;`
    `}`


    `input:checked + p {`
      `background: #F9F9F9;`
      `text-decoration: line-through;`
    `}`

    `input[type="checkbox"] {`
      `margin: 20px;`
    `}`

    `p {`
      `margin: 0;`
      `padding: 20px;`
      `transition: background 0.2s;`
      `flex: 1;`
      `font-family: 'helvetica neue';`
      `font-size: 20px;`
      `font-weight: 200;`
      `border-left: 1px solid #D1E2FF;`
    `}`
  `</style>`
  
  `<div class="inbox">`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>This is an inbox layout.</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Check one item</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Hold down your Shift key</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Check a lower item</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Everything in between should also be set to checked</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Try do it without any libraries</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Just regular JavaScript</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Good Luck!</p>`<br/>
    `</div>`<br/>
    `<div class="item">`<br/>
      `<input type="checkbox">`<br/>
      `<p>Don't forget to tweet your result!</p>`<br/>
    `</div>`<br/>
  `</div>`<br/>

`<script>`<br/>
`const checkboxes = document.querySelectorAll('.inbox input[type="checkbox"]');`<br/>

`let lastChecked;`<br/>

`function handleCheck(e) {`<br/>
  `let inBetween = false;`<br/>
  `if (e.ctrlKey && e.shiftKey && this.checked) {`<br/>
    `checkboxes.forEach(checkbox => {`<br/>
      `console.log(checkbox);`<br/>
      `if (checkbox === this || checkbox === lastChecked) {`<br/>
        `inBetween = !inBetween;`<br/>
        `console.log('Starting to check them in between!');`<br/>
      `}`<br/>

      `if (inBetween) {`<br/>
        `checkbox.checked = true;`<br/>
      `}`<br/>
    `});`<br/>
  `}`<br/>

  `lastChecked = this;`<br/>
`}`<br/>

`checkboxes.forEach(checkbox => checkbox.addEventListener('click', handleCheck));`<br/>
`</script>`<br/>
`</body>`<br/>
`</html>`<br/>