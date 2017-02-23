<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK for monetization
=====
##Overview
Babator monetization manages your content and monetization.
When 'onBabatorMonetizationPlayerReady' callback is called, you need to disable your player, and place BabatorMonetizationPlayer on screen.
Now sit back and relax. let us do the rest for you.

### Dependencies
Since BabatorMonetizationPlayer is an Exoplayer object, you need to add that to your application dependencies.<br />
You also need to add a view to your layout xml file.
```
compile 'com.google.android.exoplayer:exoplayer:r2.2.0'
```
### Imports
```
import com.babator.monetization.BabatorPlayers.BabatorMonetizationPlayer;
```

### Add an Exoplayer element to your layout
```
<com.google.android.exoplayer2.ui.SimpleExoPlayerView android:id="@+id/player_view"
            android:focusable="true"
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>
###Register to BabatorMonetizationPlayerListener:
```

###Exoplayer class members
```
private SimpleExoPlayerView simpleExoPlayerView;
private SimpleExoPlayer mPlayer;
```

### Babator callback
```
mBabatorViewHandler.getBabator().setBabatorMonetizationPlayerListener(new Babator.BabatorMonetizationPlayerListener() {
    @Override
    public void onBabatorMonetizationPlayerReady(BabatorMonetizationPlayer player) {
        try {
            if (player != null) {
                ViewGroup parentInActivity = (ViewGroup) simpleExoPlayerView.getParent();
                parentInActivity.removeView(simpleExoPlayerView);
                mPlayer.release();
                mPlayer = null;

                simpleExoPlayerView = player.getSimpleExoPlayerView();
                mPlayer = simpleExoPlayerView.getPlayer();
                ViewGroup parentInBabator = (ViewGroup) simpleExoPlayerView.getParent();
                parentInBabator.removeView(simpleExoPlayerView);
                parentInActivity.addView(simpleExoPlayerView);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }

    }
});
```
[See Basic Demo](https://github.com/Babator/android-demo-app)
