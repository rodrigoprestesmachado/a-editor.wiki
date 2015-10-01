#Style outside the editor


***

**Note:** _Tested in Chrome (45.0.2454.101 for OSX 10.10.05) and Chromium 45.0.2454.85 for Ubuntu 14.04_

***


The editor has some classes to style from out side the editor: ```.textEditor```, ```.textArea```, ```.menu```. The ```.textEditor``` class, controls the area occupied by the editor in the page. The ```.textArea``` class, controls the style of text area. The class ```.menu```, controls the style of the menu. So, you can use these classes to change the style of the editor, for example:

```css 
    a-editor /deep/ .textEditor {
        border-style: solid;
        border-width: 1px;
        border-color: blue;
                
        width: 800px;
        height: 80%;
                
        position: absolute; 
        top: 0; 
        left: 20%;
    }
              
    a-editor /deep/ .textArea {
        font-family: "arial";
        font-size: 16px;
        border-color: green;
    
        margin: 0 auto;
        border-style: solid;
        border-width: 1px;
        width: 100%;
        height: 90%;
    }
              
    a-editor /deep/ .menu {
        border-style: solid;
        border-width: 1px;
        border-color: red;
        width: 60%;
        height: 5%;
        margin: 0 auto;
    }
```
As you can see, you need to use ```a-editor /deep/``` to select the class inside the editor. If you want to style the html elements like buttons or select, you can use the selectors: ```a-editor /deep/ button``` or ```a-editor /deep/ select```.