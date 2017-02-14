<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK for monetization
=====
##Overview
Babator monetization manages your content and monetization.
When 'onBabatorMonetizationPlayerReady' is called you need to disable yor player, and place Babator player on screen.
Now sit back and relax. let us do the rest for you.

### Imports
import babatormonetizationsdk.babator.com.babatormonetizationplayer.BabatorPlayers.BabatorMonetizationPlayer;<br />

###Register to BabatorMonetizationPlayerListener:
```
mBabatorViewHandler.getBabator().setBabatorMonetizationPlayerListener(new Babator.BabatorMonetizationPlayerListener() {
    @Override
    public void onBabatorMonetizationPlayerReady(BabatorMonetizationPlayer player) {
        try {
            if (player != null) {
                ViewGroup parentInActivity = (ViewGroup) simpleExoPlayerView.getParent();
                parentInActivity.removeView(simpleExoPlayerView);
                mPlayer.release();
                //simpleExoPlayerView = null;
                mPlayer = null;

                simpleExoPlayerView = player.getSimpleExoPlayerView();
                mPlayer = simpleExoPlayerView.getPlayer();
                ViewGroup parentInBabator = (ViewGroup) simpleExoPlayerView.getParent();
                parentInBabator.removeView(simpleExoPlayerView);
                parentInActivity.addView(simpleExoPlayerView);

                Toast.makeText(mContext, "Babator Monetization Player is in the house :-)   ", Toast.LENGTH_LONG).show();
            }
        } catch (Exception e) {
            e.printStackTrace();
        }

    }
});
```
[See Basic Demo](https://github.com/Babator/android-demo-app)
