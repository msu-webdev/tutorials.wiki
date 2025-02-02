# Introduction

Page layouts on the web have come a long way since the days of using an HTML `<table>` to cobble together complex designs. Not only were these pages bulky, but they were inaccessible to screen readers and other assistive devices. Today, modern CSS gives us a suite of tools for wrangling typography and moving objects around a browser window without too much trouble. In this tutorial we'll take a look a common layout that uses CSS Grid and Flexbox together, and use [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/--*) to DRY up our stylesheet.

![](https://github.com/msu-webdev/tutorials/blob/main/images/picsum.gif)

## Prerequisites
* A deployed copy of the [HTML boilerplate](https://github.com/msu-webdev/html-boilerplate) template
* Optional: you can also use the [11ty Boilerplate](https://github.com/msu-webdev/11ty-boilerplate) if you want to add SSG functionality.

# Markup

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Homepage</title>
    <link rel="stylesheet" href="screen.css">
  </head>
  <body>
    <h1>Home</h1>
    <nav>
      <ul>
        <li><a href="index.html" class="active">Home</a></li>
        <li><a href="about.html">About</a></li>
      </ul>
    </nav>
    <script src="index.js"></script>
  </body>
</html>
