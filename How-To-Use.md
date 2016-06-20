<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

<a name="using-babtor-sdk" />
Using Babator SDK
=====


### Add property declaration

```
private BabatorViewController mBabatorViewController;
```
###Create BabatorViewController instance:
```
mBabatorViewController = BabatorViewController.init(API_KEY);
        mBabatorViewController.setRecommendationSize(10);
        mBabatorViewController.setBabatorViewConrollerListener(new BabatorViewController.BabatorViewControllerListener() {
            @Override
            public void onVideoSelected(BabatorViewController controller, BBVideoParams videoParams) {
                //video selected on list
            }
        });
        mBabatorViewController.setPlayer(mPlayer);```

### Listen to Delegate Methods

```

```

[See Basic Demo](https://github.com/Babator/android-demo-app)
