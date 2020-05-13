# Forms


A `<form action="" method="post"> </form>` tag performs the following:

1. **Action**: where the form sends the data to (google, sigin validation, etc..). This is part of the Backend 
2. **Method**: what HTTP method (get/post)
    - post: when adding data to a database or something similar, such as signing up for Facebook or Instagram. We input our information and that information is added to their database. 

    - get: This is a request to the server to return something for us, such as when using a search engine to look for something. 

```html
    <form>
		
		<input type="text" placeholder="username">
		<input type="password" placeholder="password">
		<button>Submit</button>
		<input type="submit">
	</form>

```

`<input>` tag is what goes inside of the form. The text input, password etc. 

The following is an a example of a simple form with different `<input>` tag types

```html
	<form>
		<input type="text">
		<input type="date">
		<input type="color">
		<input type="file">
		<input type="checkbox">
	</form>
```
#### placeholder attribute

```html
<input type="text" placeholder="username">
```

the `placeholder="some-text"` attribute displays temporary in the form the text in the quation marks. In the example above it will display "username"


### Labels

labels let us add captions to individual elements in the form. Labels are important to make the website accessible (e.g. impared people, blind). The software used by a person might be blind will look for the **label tags**  

First way to use the `<label>` tag:
```html
<form>
    
    <label>
        Username:
        <input type="text" placeholder="username">
    </label>

    <label>
        Password: 	
        <input type="password" placeholder="password">
    </label>
    <input type="submit">
</form>
```

Second way to use the `<label>` tag:

```html
<form>
    <label for="username">Username:</label>
	<input id="username" type="text">
	<label for="password">Password:</label>
	<input id="password" type="password">
</form>
```

In the second approach, label tag has the "**for**" attribute which gives the label a "**label-id**" that is use in the `<input>` tag using the attribut "**id**" as shown in the example above. 



# Form Validation

Validation refers to the ability to enforce rules and structure in different parts of the form. Example: "don't leave a blank input in the form", "Must have these characters"


```html
<form>
    <label for="username">Username:</label>
    <input id="username" type="text" required>
    <label for="password">Password:</label>
    <input id="password" type="password" required>
    <input type="submit">		
</form>	
```

the "**required** attribute was added to the `<input>` tag. 

Another form of validation is the **data type or format of the data**. For example check that an entered e-mail is in the valid sintax form. 

```html
<form>
    <label for="email">email:</label>
    <input id="eamil" type="email" required>
    <label for="password">Password:</label>
    <input id="password" type="password" required>
    <input type="submit">		
</form>	
```