You need to use:

```Java
mRadioManager.updateNotification("text first row on the stream player", 
                                                         "text second row on the stream player",
                                                          R.drawable.default_art);  //your picture 
```
but only after the stream was loaded, if not, the code is ignored.