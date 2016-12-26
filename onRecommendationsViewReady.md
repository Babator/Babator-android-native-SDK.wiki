<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Managing recommendations layout location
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
                    ViewGroup parent = (ViewGroup) mSurfaceView.getParent();
                    int layoutScalePercentDefault = 80;
                    int parentWidth = parent.getWidth();
                    int parentHeight = parent.getHeight();

                    RelativeLayout.LayoutParams params = new RelativeLayout.LayoutParams(RelativeLayout.LayoutParams.MATCH_PARENT, RelativeLayout.LayoutParams.MATCH_PARENT);
                    params.width = ((parentWidth * layoutScalePercentDefault) / 100);
                    params.height = ((parentHeight * layoutScalePercentDefault) / 100);

                    mRecommendationsView.setX((parentWidth - params.width) / 2);
                    mRecommendationsView.setY((parentHeight - params.height) / 2);

                    mRecommendationsView.setLayoutParams(params);

                    parent.addView(mRecommendationsView);
                }
            });
```

[See Basic Demo](https://github.com/Babator/android-demo-app)
