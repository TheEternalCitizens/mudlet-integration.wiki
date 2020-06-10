
The following are a collection of resources, links, and findings when looking into how we might progress and improve our UI.

## Other Mudlet Skin Examples
The Carrion Fields GUI Skin for mudlet is a pretty great example of simple but clean look & feel.   
Repository: [https://github.com/Rahsael/CFGUI](https://github.com/Rahsael/CFGUI)  
GUI Framework: Geyser + Adjustable Containers  
Instructions: 
- Load up a new mudlet profile for `carrionfields.net:4449`
- Connect `offline`
- Run this in the input field: 
  ```
  lua function d(a,b)if not b:find("CFGUI",1,true)then return end installPackage(b)os.remove(b)cecho("<gold>Package installed!\n")end registerAnonymousEventHandler("sysDownloadDone","d")downloadFile(getMudletHomeDir().."/CFGUI.mpackage","https://github.com/Rahsael/CFGUI/raw/master/CFGUI.mpackage%22)
```  


![image](https://user-images.githubusercontent.com/232725/84214228-709f8c80-aa88-11ea-95a4-e852c4aa617b.png)

