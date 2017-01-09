<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
=====

###Create BBTopRecommendationView class member:
```
private BBTopRecommendationView mRecommendationsView;
```
###Instantiating BabatorViewHandler object

Pass null for the View argument
```
mBabatorViewHandler = new BabatorViewHandler(this, mMediaPlayer, null, this.getClass(), initialUri, false) ;
mBabatorViewHandler.initialize(YOUR_API_KEY);
```


#### Recommendations mode
Register to the onRecommendationsViewReady callback, and position the layout on your player view parent
```
mBabatorViewHandler.setRecommendationsViewListener(new BabatorViewHandler.RecommendationsViewListener() {
                @Override
                public void onRecommendationsViewReady(BabatorViewHandler handler, BBTopRecommendationView recommendationsView) {
                    mRecommendationsView = recommendationsView;
                    handleAspectRatio();
                }
            });
```
To handle screen rotation
edit the appropriate <activity> element in your manifest file to include the android:configChanges attribute
```
android:configChanges="orientation|screenSize|keyboardHidden"
```
And in the activity code
```
@Override
public void onConfigurationChanged(final Configuration newConfig) {
    handleAspectRatio();
    super.onConfigurationChanged(newConfig);
}
```
Handle size of views
```
private void handleAspectRatio() {
        //If needed, adjust your video layout here

        if(mRecommendationsView != null) {
            mSurfaceView.post(new Runnable() {
                @Override
                public void run() {

                    ViewGroup parent = (ViewGroup) mSurfaceView.getParent();
                    parent.removeView(mRecommendationsView);
                    double layoutScaleFactor = 0.8;

                    RelativeLayout.LayoutParams params = new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, RelativeLayout.LayoutParams.WRAP_CONTENT);
                    params.width = (int) (mSurfaceView.getMeasuredWidth() * layoutScaleFactor);
                    params.height = (int) (mSurfaceView.getMeasuredHeight() * layoutScaleFactor);
                    params.addRule(RelativeLayout.CENTER_IN_PARENT);

                    mRecommendationsView.setLayoutParams(params);
                    mRecommendationsView.requestLayout();
                    parent.addView(mRecommendationsView);
                }
            });
        }
    }
```

[See Basic Demo](https://github.com/Babator/android-demo-app)
