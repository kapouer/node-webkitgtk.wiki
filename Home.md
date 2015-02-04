How to
======

Use it as a gui tool ?
----------------------

Since webkitgtk >= 2.7.4, transparent windows are possible), see ![this snapshot](https://cloud.githubusercontent.com/assets/131406/6050146/9dba5fc0-acbd-11e4-8488-52004f3655cb.png)

and this code:

```
var W = require('webkitgtk')
W({offscreen:false})
.load('http://granze.github.io/flip-clock/components/flip-clock/demo.html', {
	transparent: true,
	decorated: false,
	style: 'html,body {background-color:transparent !important;opacity:0.8}',
	width: 600,
	height: 200
})
.wait('load').run(function() {
	var f = document.querySelector('flip-clock');
	document.body.innerHTML = "";
	document.body.appendChild(f);
})
.wait('unload')
```