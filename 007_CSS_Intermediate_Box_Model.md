# The Box Model

In a document, each element is represented as a rectangular box.
In CSS, each of these rectangular boxes is described using the standard box model. Each box has four edges: the margin edge, border edge, padding edge, and content edge.


There are **four** properties that can be manipulated:

1. Content
2. Padding
3. Border
4. Margin 
    - Usually used to add margins between elements

**Box Model**
![Box Model](images/007_CSS_intermediate_Box_Model/box_model_01.png) 


**Example**

```css
p{
    
    height: 200px;
    
    width: 200px;
    width: 50%;
    /* this will be 50% of the parent element. If window size changes 
       also the element size changes */

    padding: 10px; /* this is applied on all sides */
    padding-left: 40px;

    margin: 100px; /* applies to all sides */
    margin-top: 20px; 
    margin: 10 40px 400px 100px; /* margin: top right bottom left */

    margin: 0 auto 0 auto;  /* this will center the element */
    margin: 0 auto;         /* same as above line */
    margin: 50px 20px;      /* 50px on top and bottom and 20px on right and left */


    border: 2px solid blue;
    border-top: 3px; 
}
```