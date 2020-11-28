pzplUI provides a way to lay out your elements based on flexbox.
### Get started
You've got to create a div with the class of `flexbox`<br>
Next up, for every element you want to be placed in the div, assign a column class to them.
Here's the example result:
```html
<div class="flexbox">
        <div class="column">
		<p>First column</p>
        </div>
        <div class="column">
		<p>Second column</p>
        </div>
        <div class="column">
		<p>Third column</p>
        </div>
        <div class="column">
            	<p>Fourth column</p>
	</div>
</div>
```
### Column Sizing
You can add another class to the div with the class of column.<br>
For example:
```html
<div class="flexbox">
	<div class="column flex-40">
		<p class="showcasegrid bg-success">flex-40</p>
	</div>
	<div class="column">
		<p class="showcasegrid bg-success">Second column</p>
	</div>
	<div class="column">
		<p class="showcasegrid bg-success">Third column</p>
	</div>
</div>
```
![flex classes](https://raw.githubusercontent.com/ProgramistaZpolski/pzplUI/master/wikiimg/Screenshot_2020-11-28%20pzplUI.png)
### Multiline class
The multiline class automatically puts your colums into several rows.<br>
![allinone](https://raw.githubusercontent.com/ProgramistaZpolski/pzplUI/master/wikiimg/Screenshot_2020-11-28%20pzplUI(1).png)<br>
All the items in this picture are in one div, with the class of multiline:
```html
<div class="flexbox multiline"> 
	<div class="column flex-45">
		<p class="showcasegrid bg-success">First column</p>
	</div>
	<div class="column">
		<p class="showcasegrid bg-success">Second column</p>
        </div>
        <div class="column">
		<p class="showcasegrid bg-success">Third column</p>
        </div>
        <div class="column flex-40">
		<p class="showcasegrid bg-success">Second column</p>
        </div>
	<div class="column">
		<p class="showcasegrid bg-success">Third column</p>
	</div>
    </div>
```
### Example
[Try it out on jsfiddle](https://jsfiddle.net/ProgramistaZpolski/hb80dwot/12/)