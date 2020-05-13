# Dropdown, Radio and Check button

#### radio tag:
```html
<input type="radio">
```

#### checkbox tag:
```html
<input type="checkbox>
```

Using radio buttons to give the choice to chooice between options

```html
<p>Do you like dogs or cats? </p>
<form>
    <label for="dogs">Dogs: </label>
    <input id="dogs" type="radio">

    <label for="cats">Cats: </label>
    <input id="cats" type="radio">
</form>
```
The code above will let us chooce both options in the radio, so to fix this we do the following:

```html
<p>Do you like dogs or cats? </p>
<form>
    <label for="dogs">Dogs: </label>
    <input id="dogs" type="radio" name="petChoice">

    <label for="cats">Cats: </label>
    <input id="cats" type="radio" name="petChoice">
</form>
```
We give both inputs the same name attribute. By doing so, both inputs (choices) are connected and now we can only select one of them. 

Eventhough we fix the choice problem, when we submit the form or made a choice, we would like when sending/requesting to see in the address bar what we have selected. We fix the preceeding code by adding the **value** attribute to the `<input>` tag. 

```html
<p>Do you like dogs or cats? </p>
<form>
    <label for="dogs">Dogs: </label>
    <input id="dogs" type="radio" name="petChoice" value="DOGS">

    <label for="cats">Cats: </label>
    <input id="cats" type="radio" name="petChoice" value="CATS">
</form>
```

#### select tag structure

```html
<select>
    <option>Red</option>
    <option>Blue</option>
    <option>Yellow</option>
</select>
```

```html
<select>
    <option value="happy">:)</option>
    <option value="annoy">:|</option>
    <option value="sa   d">:(</option>
</select>
```


#### text-area tag


