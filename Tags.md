# HTML document skeleton 

```html
<!DOCTYPE html>
<html>
<head>
	<title></title>
</head>
<body>

</body>
</html>
```

# Basic Tags

### Header tags
```html
<h1></h1>
<h2></h2>
<h3></h3>
<h4></h4>
<h5></h5>
<h6></h6>
```

# HTML List
 Two types of list
- Ordered List
- Unordered List

### Ordered List 

```html
<ol>
    <li>item 1</li>
    <li>item 2</li>
    <li>item 3</li>
</ol>
```
### Un-ordered List
```html
<ul>
    <li>item 1</li>
    <li>item 2</li>
    <li>item 3</li>
</ul>
```

### Nested Lists

```html
<ul>
  <li>item 1</li>
  <li>item 2</li>
  <li>item 3
    <ol>
      <li>sub item 3.1</li>
      <li>sub item 3.2</li>
        <ul>
          <li>sub item 3.2.1</li>
        </ul>
    </ol>
  </li>
</ul>
```