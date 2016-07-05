<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====

### Imports
import com.babator.babatorui.BabatorViewHandler;<br />
import com.babator.babatorui.babatorcore.BBVideoParams;<br />

###Create BabatorViewHandler instance:
Use your API_KEY
```
BabatorViewHandler babatorViewHandler = new BabatorViewHandler(this, mPlayer);
babatorViewHandler.initialize(YOUR_API_KEY);
babatorViewHandler.setListener(new BabatorViewHandler.BababtorViewHandlerListener() {
    @Override
    public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {
        Uri video = Uri.parse(videoParams.getVideoId());
        mPlayer.setVideoURI(video);
    }
});

```

###Release BabatorViewHandler instance:
```
@Override
public void onBackPressed() {
    super.onBackPressed();
    if(babatorViewHandler != null){
        babatorViewHandler.dispose();
    }
}
```

[See Basic Demo](https://github.com/Babator/android-demo-app)
