## Breytti hvað maður þarf að skrifa og útkomunni.<br/>
`<!DOCTYPE html>`<br/>
`<html lang="en">`<br/>
`<head>`<br/>
  `<meta charset="UTF-8">`<br/>
  `<title>Key Detection</title>`<br/>
  `<script type="text/javascript" src="https://www.cornify.com/js/cornify.js"></script>`<br/>
`</head>`<br/>
`<body>`<br/>
`<script>`<br/>
`const pressed = [];`<br/>
`const secretCode = 'idkfa';`<br/>

`window.addEventListener('keyup', (e) => {`<br/>
  `console.log(e.key);`<br/>
  `pressed.push(e.key);`<br/>
  `pressed.splice(-secretCode.length - 1, pressed.length - secretCode.length);`<br/>
  `if (pressed.join('').includes(secretCode)) {`<br/>
    `console.log('DOOM!!!');`<br/>
    `cornify_add();`<br/>
  `}`<br/>
  `console.log(pressed);`<br/>
`});`<br/>
`</script>`<br/>
`</body>`<br/>
`</html>`