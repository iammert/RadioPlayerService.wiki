In RadioListener.java, add:
```Java
void onRadioClosed();
```
in RadioPlayerService.java, add:
```Java
private void notifyPlayerClosed() { 
        for (RadioListener mRadioListener : mListenerList) {  
            mRadioListener.onRadioClosed();
        }
    }
```
in function stopFromNotification() inside the same java file, add:
```Java
notifyPlayerClosed();
```
after:
```Java
stop();
```

That's all :+1: