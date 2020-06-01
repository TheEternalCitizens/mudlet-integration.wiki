Please list the sites you use for lua and mudlet reference development here.

lua Basics<br>
[lua basics videos](https://www.youtube.com/playlist?list=PLxgtJR7f0RBKGid7F2dfv7qc-xWwSee2O)<br>
[Lua.org starting site](https://www.lua.org/start.html)<br>
[lua reference manual](https://www.lua.org/manual/5.3/)<br>

Mudlet Basics<br>
[Mudlet BASIC Trigger & Aliase tutorial](https://wiki.mudlet.org/w/Manual:Introduction#Making_a_Targetting_Alias)<br>
[Mudlet Manual](https://wiki.mudlet.org/w/Manual:Contents#Browsing_the_manual)

GUI Or UI<br>
[Geyser Tutorials](https://wiki.mudlet.org/w/Manual:Geyser) Parthia used mudlet's Geyser UI API.<br>
[Geyser functions and variables](https://www.mudlet.org/geyser/files/index.html)<br>
[GUIframe - Drag and Drop Framework](https://forums.mudlet.org/viewtopic.php?f=6&t=22636) A geyser addon, that Parthia currently uses as its default UI manager.<br>
A method to easily apply affects to geyser labels is [setLabelStyleSheet](https://wiki.mudlet.org/w/Manual:UI_Functions#setLabelStyleSheet).<br>
[QT Stylesheets](https://doc.qt.io/qt-5/stylesheet-reference.html) Useful for the list of properies. The only item (That I know of) that we have access to in `List of Stylable Widgets` is QLabel.<br>
[emoji's](https://www.iemoji.com/emoji-cheat-sheet/all) Copy the glyf directly not the short hand.<br>

Strings<br>
[Lua String Patterns](https://www.lua.org/pil/20.2.html) patterns used during string searches.<br>
[Lua String Functions](https://docs.coronalabs.com/api/library/string/index.html) functions used during string searches.<br>
[Regex Cheatsheet](https://www.rexegg.com/regex-quickstart.html) regex is supported in mudlet. For example you can use regex for triggers.<br>
[http://rrthomas.github.io/lrexlib/manual.html#match](Regex String Functions)<br>
[Mudlet's supported regex functions](http://rrthomas.github.io/lrexlib/manual.html) All string functions have a regex clone. For example rex.gsub rather than string.gsub.

Tables<br>
[Mudlets Table functions](https://wiki.mudlet.org/w/Manual:Table_Functions#table.update)

Text to speech<br>
[Text to speech overview](https://wiki.mudlet.org/w/Manual:Text-to-Speech)<br>
[Text to speech functions](https://wiki.mudlet.org/w/Manual:Text_to_Speech_Functions)<br>

docs.coronalabs.com is referenced in several links. In all the cases of the links used I referenced libraries supported by mudlet out of the box. If you browse to other locations on that site, there may be libraries that you would need to import into mudlet. I use that site because I liked its format.