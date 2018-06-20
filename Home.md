# Materialize: OptionBox Plugin

This plugin is an attempt to create an insanely light-weight user interface control that is not quite as intrusive as a modal state dialog, but allows more than just navigation functionality offered by the Materialize drop-down component. This plugin uses the Materialize user interface library as well as jQuery.

* [Visit the Materialize homepage](https://materializecss.com/)

## Include Resource Files
Include the style sheet:
`<link rel="stylesheet" href="optionbox.css">`
Include the script file:
`<script src="optionbox.js"></script>`

## Initialize the Plugin
```javascript
$( document ).ready(function() {
    $(".optionbox").OptionBox({
        width: 'auto'
});
`