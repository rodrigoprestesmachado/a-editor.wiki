# Using A-Editor

After install, to use a-editor tag, first, you need to import Webcomponents from Polymer framework and import ```a-editor.html``` file. Take a look in the below example:  

```html
<!DOCTYPE html>
<html lang="pt-br">
    <head>
        <meta charset="utf-8">
        <!-- 1) Import Webcomponents from Polymer -->
        <script type="text/javascript" src="../../webcomponentsjs/webcomponents.min.js"></script>
        <!-- 2) Import A-Editor -->
        <link rel="import" href="../a-editor.html">
        <!-- 3) Import JQuery (Used only to wait the DOM be ready) -->
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js"></script>
        <!-- 4) Import a event listener -->
        <script type="text/javascript" src="events.js"></script>
    </head>
    <body touch-action="auto">
         <!-- Using a-editor tag -->
         <a-editor></a-editor>
     </body>
</html>
```
A-Editor uses an event called ```htmlText``` to export/send the text (result of work). So, you need to create a listener for this event, in this example, we used JQuery to wait the DOM be ready. The ```event.js``` file shows how to implement an event listener for A-Editor, take a look:

```javascript
$(document).ready(function() {
    var aEditor = document.querySelector("a-editor");
    aEditor.addEventListener("htmlText", function(e) {
        alert(e.detail.htmlText);
    }); 
});
```
Please, look at [example directory](https://github.com/rodrigoprestesmachado/a-editor/tree/master/example) for more information.


