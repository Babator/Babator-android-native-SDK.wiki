<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

## Using Babator Fragment

### Overview

Babator Fragment is an android Fragment holding an android RecyclerView with a list of Babator players.
You can simply add this fragment to your native app, and instantly have a Video section.
All you need to is add the player’s view to a container.
Now sit back and relax. let us do the rest for you.<br />

(Note: This module is available as of SDK version 0.4.0.1)


### Imports
```
import com.babator.babatorui.babatorFragment.BabatorFragment;
```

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
BabatorFragment newFragment = new BabatorFragment();
Bundle bundle = new Bundle();
bundle.putString(BabatorFragment.KEY_API_KEY, YOUR_API_KEY);
bundle.putString(BabatorFragment.KEY_INITIAL_URI, INITIAL_URI);
newFragment.setArguments(bundle);
android.support.v4.app.FragmentTransaction transaction = getSupportFragmentManager().beginTransaction();
transaction.replace(R.id.flFragments, newFragment);
transaction.commit();
```
[See Basic Demo](https://github.com/Babator/android-demo-app)
