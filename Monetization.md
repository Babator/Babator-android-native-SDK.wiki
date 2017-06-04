<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

## Using Babator monetization module

### Overview

Babator monetization manages your content and monetization.
When 'onBabatorMonetizationPlayerReady' callback is called, you need to disable your player, and place BabatorMonetizationPlayer on screen.
Now sit back and relax. let us do the rest for you.<br />

(Note: This module is available as of SDK version 0.2.0.4)

### Dependencies
Since BabatorMonetizationPlayer is an Exoplayer object, you need to add that to your application dependencies.<br />
```
compile 'com.google.android.exoplayer:exoplayer:r2.2.0'
```
### Imports
```
import com.babator.babatorui.BabatorViewHandler;
import com.babator.babatorui.babatorcore.BBRecommendation;
import com.babator.babatorui.babatorcore.BBVideoParams;
import com.babator.babatorui.babatorcore.Babator;
import com.babator.babatorui.babatorcore.interfaces.BBVideoMetaData;
import com.babator.babatorui.monetization.BabatorPlayers.BabatorMonetizationPlayer;
import com.babator.babatorui.monetization.IMA.BBIMAManager;
```
<!---
### Add an Exoplayer element to your layout
```
<com.google.android.exoplayer2.ui.SimpleExoPlayerView android:id="@+id/player_view"
            android:focusable="true"
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>
```
-->
### Exoplayer class members
```
private SimpleExoPlayerView simpleExoPlayerView;
private SimpleExoPlayer mPlayer;
```

### Register to BabatorMonetizationPlayerListener:
```
mBabatorViewHandler.getBabator().setBabatorMonetizationPlayerListener(new Babator.BabatorMonetizationPlayerListener() {
  @Override
                    public void onBabatorMonetizationPlayerReady(BabatorMonetizationPlayer player) {
                        try {
                            if (player != null) {
                                mPlayer.release();  //release current player
                                mPlayer = null; //and null it

                                mBabatorMonetizationPlayer = player;
                                ViewGroup parentInActivity = (ViewGroup) simpleExoPlayerView.getParent();    //get view parent of current player
                                parentInActivity.removeView(simpleExoPlayerView);   //remove current player view

                                parentInActivity.addView( mBabatorMonetizationPlayer.getBBMonetizationView());

                                simpleExoPlayerView = mBabatorMonetizationPlayer.getSimpleExoPlayerView();
                                mPlayer = simpleExoPlayerView.getPlayer();

                                Toast.makeText(mContext, "Babator Monetization is in the house :-)", Toast.LENGTH_LONG).show();
                            }
                        } catch (Exception e) {
                            e.printStackTrace();
                        }

                    }

                    @Override
                    public void onPlayerPaused(long position) {

                    }

                    @Override
                    public void onPlayerPlayed() {

                    }

                    @Override
                    public void onPlayerSeeked(long position) {

                    }

                    @Override
                    public void onRecommendationsFetched(BBRecommendation recommendations) {

                    }
  });
```
[See Basic Demo](https://github.com/Babator/android-demo-app)
