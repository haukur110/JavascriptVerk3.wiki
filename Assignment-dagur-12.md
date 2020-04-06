Breytti hvað maður þarf að skrifa og útkomunni.<br/>
`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
  `<meta charset="UTF-8">`
  `<title>Key Detection</title>`
  `<script type="text/javascript" src="https://www.cornify.com/js/cornify.js"></script>`
`</head>`
`<body>`
`<script>`
`const pressed = [];`
`const secretCode = 'idkfa';`

`window.addEventListener('keyup', (e) => {`
  `console.log(e.key);`
  `pressed.push(e.key);`
  `pressed.splice(-secretCode.length - 1, pressed.length - secretCode.length);`
  `if (pressed.join('').includes(secretCode)) {`
    `console.log('DOOM!!!');`
    `cornify_add();`
  `}`
  `console.log(pressed);`
`});`
`</script>`
`</body>`
`</html>`