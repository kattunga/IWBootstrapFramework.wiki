### Example of use

Third party plugins are very easy to include in your project.<br>
There are several examples in main demo application.<br>
We are going to explain the use of one of them step by step.

#### How to use the Boostrap Table plugin in your proyect.

1. Put a TIWBSText control on your form.<br>
We will use this control because it is the more adequate for a table.
We need to chose the control that better adapt to the plugin.<br>
For example for the Select2 plugin we will use a TIWBSSelect.

2. Set property TagType.<br>
`TagType := 'table';`<br>
We need to render a <table> tag to apply the Boostrap Table

3. Set property ScriptInsideTag.<br>
`ScriptInsideTag := False;`<br>
When the Boostrap Table is applied the content of the <table> tag is replaced so we need to put our sripts outside the tag.

4. Set property Script.<br>
`$('#{%htmlname%}').bootstrapTable({%options%}); `


### Recommended Plugins
Here are some recommended plugins that can be successfully integrated with IWBF.

#### Bootstrap Dynamic Tabs (Included)

Automatically makes Bootstrap nav-tabs and nav pils responsive.

https://github.com/kattunga/Bootstrap-Dynamic-Tabs

#### Bootstrap Select

A custom select / multiselect for Bootstrap using button dropdown, designed to behave like regular Bootstrap selects.

https://github.com/silviomoreto/bootstrap-select

#### Select2

Select2 gives you a customizable select box with support for searching, tagging, remote data sets, infinite scrolling, and many other highly used options. 

https://github.com/select2/select2 <br>
https://github.com/t0m/select2-bootstrap-css/tree/bootstrap3

#### JQgrid

jqGrid is an Ajax-enabled JavaScript control that provides solutions for representing and manipulating tabular data on the web. Since the grid is a client-side solution, loading data dynamically through Ajax callbacks, it can be integrated with any server-side technology.

https://github.com/tonytomov/jqGrid

#### Bootstrap Table

An extended Bootstrap table with radio, checkbox, sort, pagination, extensions and other added features.

https://github.com/wenzhixin/bootstrap-table/

#### Bootstrap Filestyle

The Bootstrap Filestyle is a plugin for jquery-based component library could Twitter Bootstrap, used to style the file fields of the forms.

https://github.com/markusslima/bootstrap-filestyle

#### Bootstrap File Input

An enhanced HTML 5 file input for Bootstrap 3.x with file preview for various files, offers multiple selection, and more. The plugin allows you a simple way to setup an advanced file picker/upload control built to work specially with Bootstrap CSS3 styles. It enhances the file input functionality further, by offering support to preview a wide variety of files i.e. images, text, html, video, audio, flash, and objects. In addition, it includes AJAX based uploads, dragging & dropping files, viewing upload progress, and selectively previewing, adding, or deleting files. 

https://github.com/kartik-v/bootstrap-fileinput
