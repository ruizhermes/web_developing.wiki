Tables are helpful to display tabular information among many other things. The table reference can be found at [MDN tables](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table)

Example:

```html
	<table border="1">
		<tr>
			<td>Row1 Colm 1</td>
			<td>Row1 Colm 2</td>
		</tr>
		<tr>
			<td>Row2 Colm 1</td>
			<td>Row2 Colm 2</td>
		</tr>

	</table>

	<h3>More Complete Table</h3>

	
	<table border="1">
		<tr>
			<th>Heading Colum 1</th>
			<th>Heading Colum 2</th>
		</tr>
		<tr>
			<td>Row1 Colm 1</td>
			<td>Row1 Colm 2</td>
		</tr>
		<tr>
			<td>Row2 Colm 1</td>
			<td>Row2 Colm 2</td>
		</tr>

	</table>

	<h3>Using tags for screen readers or other things???</h3>

	<table border="1">
		
		<thead>
			<tr>
			<th>Heading Colum 1</th>
			<th>Heading Colum 2</th>
		</tr>
		</thead>

		<tbody>
			<tr>
				<td>Row1 Colm 1</td>
				<td>Row1 Colm 2</td>
			</tr>
			<tr>
				<td>Row2 Colm 1</td>
				<td>Row2 Colm 2</td>
			</tr>		
		</tbody>
	</table>
```