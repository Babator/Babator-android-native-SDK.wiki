<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

### Imports
import com.babator.babatorui.BabatorViewHandler;<br />
import com.babator.babatorui.babatorcore.BBVideoParams;<br />
import com.babator.babatorui.babatorcore.Babator;<br />

###Create BabatorViewHandler instance:
```
Babator babator = new Babator(this);
babator.setRecommendationsSize(10);
babator.setPlayer(mPlayer);

BabatorViewHandler babatorViewHandler = new BabatorViewHandler(this, babator);
babatorViewHandler.initialize("YOUR_API_KEY");
babatorViewHandler.setListener(new BabatorViewHandler.BababtorViewHandlerListener() {
    @Override
    public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {
        Uri video = Uri.parse(videoParams.getVideoId());
        mPlayer.setVideoURI(video);
    }
});
```

[See Basic Demo](https://github.com/Babator/android-demo-app)
