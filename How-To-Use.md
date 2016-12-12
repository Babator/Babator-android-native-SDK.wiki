<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

### Imports
import com.babator.babatorui.BabatorViewHandler;<br />
import com.babator.babatorui.babatorcore.BBVideoParams;<br />
import com.babator.babatorui.babatorcore.interfaces.OnBabatorAds;<br />

###Create BabatorViewHandler class members:
```
private BabatorViewHandler mBabatorViewHandler;
```

###Instantiate BabatorViewHandler object:
Use your API_KEY<br />
mPlayer passed to BabatorViewHandler can be a VideoView, SimpleExoPlayerView or a JWPlayerView object
```
mBabatorViewHandler = new BabatorViewHandler(this, mPlayer, this.getClass(), initialUri);
mBabatorViewHandler.initialize(YOUR_API_KEY);
mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
    @Override
    public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {

    }
    @Override
    public void onVideoAutoPlayed(BabatorViewHandler handler, String videoUrl) {

    }
});

```
If you're using MediaPlayer (android.media.MediaPlayer), BabatorViewHandler object should be instantiated this way, where:
* mMediaPlayer is your instance of MediaPlayer
* mSurfaceView is the view on which you want the recommendations layout to be displayed
```
mBabatorViewHandler = new BabatorViewHandler(this, mMediaPlayer, mSurfaceView, this.getClass(), initialUri) ;
mBabatorViewHandler.initialize(YOUR_API_KEY);
mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
    @Override
    public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {

    }
    @Override
    public void onVideoAutoPlayed(BabatorViewHandler handler, String videoUrl) {

    }
});

```

###Release BabatorViewHandler instance:
```
@Override
public void onBackPressed() {
    super.onBackPressed();
    if(mBabatorViewHandler != null){
        mBabatorViewHandler.dispose();
    }
}

@Override
    protected void onPause() {
        super.onPause();
        if(mBabatorViewHandler != null){
            mBabatorViewHandler.dispose();
        }
    }
```

[See Basic Demo](https://github.com/Babator/android-demo-app)
