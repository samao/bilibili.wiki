# Flash调Js

* Js代码

`<javascript>
     function onFlashCall(value)
     {
        //do some things
     }
</javascript>`

* Flash代码

`ExternalInterface.call("onFlashCall","hello world!")`

# Js调Flash

* Js代码

`<javascript> 
    function getSWF()
    {
        if(navigator.appName.indexOf("Microsoft")!=-1)
        {
             return window["AcNewPlayer"]
        }else{
             return document.getElementById("AcNewPlayer")
        }
    }
    getSWF().sayHello("hello World!")
</javascript>`

* Flash代码

`function jsCall(value:String):void
{  
trace("JS say:",value);
}
ExternalInterface.addCallBack("sayHello",jsCall)`