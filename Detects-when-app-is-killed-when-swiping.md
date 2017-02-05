To detect when app is killed, you need to create a new class, let's call it StickyService.java:
```Java
import android.app.Service;
import android.content.Intent;
import android.os.IBinder;
import android.support.annotation.Nullable;

import be.medias.library.radio.RadioManager;

public class StickyService extends Service {
    private SharedPreferences mPrefs;
    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        return START_STICKY;
    }

    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public void onTaskRemoved(Intent rootIntent) {
        if(RadioManager.getService() != null)
            RadioManager.getService().stopFromNotification();
    }
}
```
Add it to your manifest (add it somewhere inbetween your `<application>` tags.)

`<service android:name="StickyService"></service>`

and launch this service from your main activity in the onCreate() method:
```Java
 Intent stickyService = new Intent(this, StickyService.class);
        startService(stickyService);
```

So now, notifications are removed from notification tray when the user swipe the app to kill it!
You can of course add whatever you want inside the onTaskRemoved() method :+1: 