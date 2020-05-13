# Fonts

There are many fonts available to use. The website [CSS Font Stack](https://www.cssfontstack.com/) shows depending on the computer used, what is the percentage that the machine will have a given font. In other words, the system fonts that comes in a machine.


### Font Family

```css
p {
    font-family : Arial;
    font-family : "Arial"; # use this notation if font does not have single name
}
```

### Font Size

- using pixels:

```css
h1{
    font-size: 200px;
}
```

- using **em** which is a relative size. Reference https://developer.mozilla.org/en-US/docs/Web/CSS/font-size 

- this property makes the font size **DYNAMIC**. When defining the font-size property,an **em** is equal to the font size of the element on which the em is used. 

```css
span{
    font-size: 2.0em;
}
```

This will make the font that is within the `<span>` tag to be **twice** the size of the size of that font element. For example; if the `<span>` tag is inside the `<p>` tag and the paragraph font size is set to 16px, then the the font size would be 32px. 

Example:

```html
<p>Bacon ipsum dolor amet short loin <span>strip steak</span> leberkas 
ribeye beef pork loin pork belly drumstick frankfurter. Corned beef 
ball tip pork belly pig.</p>
```

Example: Inheriting sizes

```css
body{
    font-size:10px;
}

/* h1 font size will be 5 times bigger than the body font size */
h1{
    font-size:5.0em; 
}
/* paragraph will be 2 times bigger than the body font size*/
p{
    font-size:2.0em;
}
/* span font will be 2 times bigger than the paragraph one coz span is inside 
the paragraph */
span{
    font-size:2.0em;
}
```

### Font Weight

How thick (bold) or light the font is. 

```css
p{
    font-weight:bold;
    font-weight: 100; /* range from 100 - 800 in increments of 100 hundred */
}
```

### Line Height

Controls the height of a given line

```css
p{
    line-height:2;
}
```

### Text Align 

Controls how the text of a given element is aligned : to left, to rigth or center

```css
h1{
    text-align:center; /* center, right, left */
}
```

### Text Decoration

Produces **underline**, **overline**, **line-through**

```css
p{
    text-decoration: underline;
}

h1{
    text-decoration: line-through;
}
```


# Custom Fonts

### Google Fonts

- We use custom fonts since different computer might not carry the font used in the page we are creating. 

- We can use [Google fonts](https://fonts.google.com/)

- A quick tutorial can be found in this [video](https://www.youtube.com/watch?v=Z3JR6mEWEEo&feature=youtu.be)

- Once Google fonts are selected copy the code into the **header file** of your page and use like any other font.

Example: Adding "Indie Flower" and "Raleway" fonts

```html
<head>
	<title>Fonts</title>
	<link rel="stylesheet" type="text/css" href="styles.css">

    <!-- Google Fonts added -->
    <link href="https://fonts.googleapis.com/css2?family=Indie+Flower&family=Raleway&display=swap" rel="stylesheet">

    
</head>

<!-- css file -->

h1{
    font-family: 'Indie Flower', cursive;
}
p{
    font-family: 'Raleway', sans-serif;
}
```


