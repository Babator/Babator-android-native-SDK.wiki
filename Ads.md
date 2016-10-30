<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK with Ads manager
=====

### Imports
import com.babator.babatorui.babatorcore.interfaces.BBAdsHandler;<br />


###Create BBAdsHandler listener:
```
private BBAdsHandler mBBAdsHandler;
```
###Set a BBAdsHandler listener:
```
mBBAdsHandler = mBabatorViewHandler.getBabator();
```
###Notify Babator on ads events:
```
@Override
    public void onAdEvent(AdEvent adEvent) {
        switch (adEvent.getType()) {
            case STARTED:
                mBBAdsHandler.onAdEventChanged(BBAdsHandler.AdEvent.started);
                break;
            case COMPLETED:
                mBBAdsHandler.onAdEventChanged(BBAdsHandler.AdEvent.ended);
                break;
            default:
                break;
        }
    }
```




[See Basic Demo](https://github.com/Babator/android-demo-app)
