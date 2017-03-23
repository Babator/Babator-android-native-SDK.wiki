<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

## Using Babator Pixel

### Overview

Babator Pixel is a player that can be added to your native app, on any activity or fragment on which there’s no player. it manages your content and monetization.
When 'onBabatorMonetizationPlayerReady' callback is called, you need to disable your player, and place BabatorMonetizationPlayer on screen.
Now sit back and relax. let us do the rest for you.<br />

(Note: This module is available as of SDK version 0.3.0.1)

### Dependencies
Since Pixel is based on an Exoplayer object, you need to add that to your application dependencies.<br />
```
compile 'com.google.android.exoplayer:exoplayer:r2.2.0'
```
### Imports
```
import com.babator.babatorui.BabatorViewHandler;
import com.babator.babatorui.babatorcore.BBVideoParams;
import com.babator.babatorui.babatorcore.Babator;
import com.babator.babatorui.babatorcore.interfaces.BBVideoMetaData;
import com.babator.monetization.BabatorPlayers.BabatorMonetizationPlayer;
import babator.com.babatorsdk.ads.BBIMAManager;
```
<!---
### Add a container FrameLayout your layout, to contain the Pixel 
```
<FrameLayout
	android:id="@+id/bb_pixel_container"
	android:orientation="horizontal"
	android:layout_width="match_parent"
	android:layout_height="wrap_content"
	android:layout_below="@+id/LinearLayoutAbove3">
</FrameLayout>
```
-->
### Class members
```
private SimpleExoPlayerView simpleExoPlayerView;
private SimpleExoPlayer mPlayer;
private BabatorViewHandler mBabatorViewHandler = null;
private BBIMAManager mAdManager;
private BabatorMonetizationPlayer mBabatorMonetizationPlayer;
```

### Register to BabatorMonetizationPlayerListener:
```
mBabatorViewHandler.getBabator().setBabatorMonetizationPlayerListener(new Babator.BabatorMonetizationPlayerListener() {
  @Override
  public void onBabatorMonetizationPlayerReady(BabatorMonetizationPlayer player) {
      try {
         if (player != null) {
                            mBabatorMonetizationPlayer = player;
                            View bbView = mBabatorMonetizationPlayer.getBBMonetizationView();
                            FrameLayout container = (FrameLayout)findViewById(R.id.bb_pixel_container);
                            if((container != null) && (bbView != null)){
                                RelativeLayout.LayoutParams lp = new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, 800);
                                bbView.setLayoutParams(lp);
                                container.addView(bbView);
                            }

                            simpleExoPlayerView = mBabatorMonetizationPlayer.getSimpleExoPlayerView();
                            mPlayer = simpleExoPlayerView.getPlayer();

                            Toast.makeText(mContext, "Babator Pixel is in the house :-)", Toast.LENGTH_LONG).show();
                        }
      } catch (Exception e) {
          e.printStackTrace();
      }

  }
  });
```
[See Basic Demo](https://github.com/Babator/android-demo-app)
