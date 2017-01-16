<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK with Ads manager
=====
##Overview
Babator can incorporate with your ads manager.
To do so, simply send your ads manager events to a BBAdsHandler object

### Imports
import com.babator.babatorui.babatorcore.interfaces.BBAdsHandler;<br />
import com.babator.babatorui.BabatorViewHandler;<br />
import com.babator.babatorui.babatorcore.BBVideoParams;<br />
import com.babator.babatorui.babatorcore.interfaces.OnBabatorAds;<br />



###Create BBAdsHandler listener:
```
private BBAdsHandler mListener;
```
###Set a BBAdsHandler listener:
```
mListener = mBabatorViewHandler.getBabator();
```
###Notify Babator on ads events:
```
@Override
    public void onAdEvent(AdEvent adEvent) {
        switch (adEvent.getType()) {
          case LOADED:
                mListener.onAdEventChanged(BBAdsHandler.AdEvent.loaded, mPlayerHandler.getAdUrl());
                mAdsManager.start();
                break;
            case STARTED:
                mListener.onAdEventChanged(BBAdsHandler.AdEvent.started, mPlayerHandler.getAdUrl());
                break;
            case CONTENT_RESUME_REQUESTED:
                mPlayerHandler.restorePlayerContent(mContext);
                break;
            case CONTENT_PAUSE_REQUESTED:
                mPlayerHandler.storeContentPosition();
                break;
            case ALL_ADS_COMPLETED:
                if (mPlayerHandler != null) {
                    mPlayerHandler.dismissAdHandling();
                }
                break;
            case COMPLETED:
                mListener.onAdEventChanged(BBAdsHandler.AdEvent.ended, mPlayerHandler.getAdUrl());
                break;
            case SKIPPED:
                mListener.onAdEventChanged(BBAdsHandler.AdEvent.skipped, mPlayerHandler.getAdUrl());
                break;
            case RESUMED:
                mListener.onAdEventChanged(BBAdsHandler.AdEvent.resumed, mPlayerHandler.getAdUrl());
                break;
            case PAUSED:
                mListener.onAdEventChanged(BBAdsHandler.AdEvent.paused, mPlayerHandler.getAdUrl());
                break;
            default:
                break;
        }
    }
```

###Handle ads error events:
```
mListener.onAdEventChanged(BBAdsHandler.AdEvent.error, mPlayerHandler.getAdUrl());
mPlayerHandler.restorePlayerContent(mContext);
```

###Playing next ad
BabatorViewHandler object notifies you once a new content video is about to be played.
If you want to play an ad...
```
mBabatorViewHandler.getBabator().setOnBabatorAds(new OnBabatorAds() {
            @Override
            public boolean shouldLoadAd(String recommendationUrl) {
                loadAds(recommendationUrl);
                return true;
            }
        });
```
[See Basic Demo](https://github.com/Babator/android-demo-app)
