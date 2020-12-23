
# Getting Started with D3
> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

## Basic Setup

Getting started with D3 is quite simple. You don't need much more than this:
```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>

<body>
  <svg width="500" height="500"></svg>
</body>

</html>
```

### Installing D3
D3 can be installed in multiple ways, such as from a CDN like [unpkg](https://unpkg.com/d3@6) or by installing via [npm](https://npmjs.org) — which is what I'll be doing.
To installed the latest version of D3, run the following command in your terminal.
```sh
yarn add d3@6 # or npm install d3@6
```

Next, make a new JavaScript file and include it before your `HTML`'s closing `</body>` tag:
```html
<body>
  ...
  <script src="./index.js" type="module"/>
</body>
```

## DOM manipulation
D3 comes with a set of useful tools to work with the DOM (Document Object Model). One of these is `select`. 
```js
import d3 from 'd3'
const svg = d3.select('svg')
```

You can also import specific modules only, instead of the entire D3 package.
```js
import { select } from 'd3'
const svg = select('svg')
```

