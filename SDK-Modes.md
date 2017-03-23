<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Babator SDK playback modes
======

### The SDK can be running in one of two modes:

'Automatic' mode: the SDK recommends next video/s and also playbacks a selected recommendation or auto-plays the next recommendation.<br />
'Recommendations' mode: the SDK recommends next video/s but does not handle its playback. the application does that.<br />
<br />
*Note*: Currently, 'Recommendations' mode is only supported if you're using MediaPlayer (android.media.MediaPlayer).<br />
#### Automatic mode is the default mode.

### Listen to Callbacks in automatic mode

onVideoSelected: informs you that the user selected a video from the recommendations layout
onVideoAutoPlayed: informs you that the video source has changed automatically
```
mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
                @Override
                public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {

                }

                @Override
                public void onVideoAutoPlayed(BabatorViewHandler handler, BBVideoParams videoParams) {

                }
            });
```


#### Recommendations mode
Set this mode: simply pass false for the 'shouldHandleContent' constructor argument
```
mBabatorViewHandler = new BabatorViewHandler(this, mPlayer, this.getClass(), initialUri, false);
```
When in 'Recommendations mode', use the BBVideoParams object on the onVideoSelected & onVideoAutoPlayed callbacks to play the correct recommendation.

[See Basic Demo](https://github.com/Babator/android-demo-app)
