# Materialize: OptionBox Plugin

This plugin is an attempt to create an insanely light-weight user interface control that is not quite as intrusive as a modal state dialog, but allows more than just navigation functionality offered by the Materialize drop-down component. This plugin uses the Materialize user interface library as well as jQuery.

* [Visit the Materialize homepage](https://materializecss.com/)
* [Visit the jQuery homepage](https://jquery.com/)

## Include Resource Files
```html
<link rel="stylesheet" href="optionbox.css">
<script src="optionbox.js"></script>
```

## Initialize the Plugin
```javascript
$( document ).ready(function() {
    $(".optionbox").OptionBox({
        width: 'auto'
});
```
## Create a Trigger Element
The trigger element should contain a **data-box** attribute identifying which OptionBox content it will control.
```html
<a class="btn optionbox-trigger" data-box="dialog-email"><i class="material-icons">email</i></a>
```

## Draw Your OptionBox
```html
<div id="dialog-email" class="optionbox">
	<div class="optionbox-padding">
		<ul>
			<li><a href="#">Send Message</a></li>
		</ul>
		<p>You can search for things here:</p>
		<hr />
		<p>You can search for things here:</p>
		<hr />
		<p>You can search for things here:</p>
		<input type="text" placeholder="Click me - I stay active" />
	</div>
</div>

```