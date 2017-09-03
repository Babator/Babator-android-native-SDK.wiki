# Babator without ads #
```
mBabatorViewHandler = new BabatorViewHandler(this, mPlayer, this.getClass(), initialUri, true);
        mBabatorViewHandler.initialize("app_key_api_key");
        mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
            @Override
            public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {
               
            }

            @Override
            public void onVideoAutoPlayed(BabatorViewHandler handler, BBVideoParams videoParams) {
                
            }
        });
```

***
# Babator's easy IMA manager #
If all you need is a simple, ready to use, IMA integration, use the following Babtor IMA wrapper:
******BBIMAManager******

### Initialize Babator as in previous exmaples:
```
private void initializeBabator() {
        if(mBabatorViewHandler != null){
            mBabatorViewHandler.dispose();
        }

        mBabatorViewHandler = new BabatorViewHandler(this, mPlayer, this.getClass(), initialUri, true);
        mBabatorViewHandler.initialize("app_api_key");
        mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
            @Override
            public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {

            }

            @Override
            public void onVideoAutoPlayed(BabatorViewHandler handler, BBVideoParams videoParams) {

            }
        });
        mBabatorViewHandler.getBabator().setOnBabatorAds(new OnBabatorAds() {
            @Override
            public boolean shouldLoadAd(String recommendationUrl) {
                loadAds(recommendationUrl);
                return true;
            }
        });

        loadAds(mContentUrl);
    }
```
### The following code creates a *****BBIMAManager adManager*****, Sets Babator SDK as the ad events listener and eventually requests the ads from IMA SDK
```
public void loadAds(String contentUrl) {
        mAdManager = new BBIMAManager(getApplicationContext(), contentUrl);
        mAdManager.setListener(mBabatorViewHandler.getBabator());
        ViewGroup adContainer = (ViewGroup) findViewById(R.id.adContainer);
        mAdManager.requestAds(mPlayer, getString(R.string.ad_tag_url), adContainer);
    }
```

***

# Custom IMA integration #
It is also possible to manuly integrate Babator with IMA ads SDK. In order to do so:
### Create BBAdsHandler listener:
```
private BBAdsHandler mBBAdsListener;
```
### Set a BBAdsHandler listener:
```
mBBAdsListener = mBabatorViewHandler.getBabator();
```
### Initialize Babator as in previous exmaples
```
mBabatorViewHandler = new BabatorViewHandler(this, mPlayer, this.getClass(), initialUri, true);
        mBabatorViewHandler.initialize("app_api_key");
        mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
            @Override
            public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {
               
            }

            @Override
            public void onVideoAutoPlayed(BabatorViewHandler handler, BBVideoParams videoParams) {
                
            }
        });
```

### Notify Babator on ads events:
```
@Override
    public void onAdEvent(AdEvent adEvent) {
        switch (adEvent.getType()) {
          case LOADED:
                mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.loaded, getAdUrl());
                mAdsManager.start();
                break;
            case STARTED:
                mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.started, getAdUrl());
                break;
            case CONTENT_RESUME_REQUESTED:
                 mVideoPlayer.setVideoPath(mContentUrl);
                 mVideoPlayer.start();
                break;
            case CONTENT_PAUSE_REQUESTED:
                mCurrentPosition = mVideoView.getCurrentPosition();
                break;
            case ALL_ADS_COMPLETED:
                if (mAdsManager != null) {
                    mAdsManager.destroy();
                    mAdsManager = null;
                }
                break;
            case COMPLETED:
                mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.ended, getAdUrl());
                break;
            case SKIPPED:
                mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.skipped, getAdUrl());
                break;
            case RESUMED:
                mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.resumed, getAdUrl());
                break;
            case PAUSED:
                mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.paused, getAdUrl());
                break;
            default:
                break;
        }
    }
```

### Handle ads error events:
```
 @Override
    public void onAdError(AdErrorEvent adErrorEvent) {
         mBBAdsListener.onAdEventChanged(BBAdsHandler.AdEvent.error, getAdUrl());
         /** Ad failed - Play content directly */
         mPlayer.setVideoPath(mContentUrl);
             if (mCurrentPosition > 0) {
                 mPlayer.seekTo(mCurrentPosition);
             }
         mPlayer.start();
```

### Playing next ad
BabatorViewHandler object notifies you once a new content video is about to be played.
In case you would like to play an ad...
```
mBabatorViewHandler.getBabator().setOnBabatorAds(new OnBabatorAds() {
            @Override
            public boolean shouldLoadAd(String recommendationUrl) {
                loadAds(recommendationUrl);
                return true;
            }
        });
```

***

# Complete activity example
### Implementing "easy IMA manager" exmaple:
```
public class VideoViewActivity extends AppCompatActivity {

    VideoView mPlayer = null;
    MediaController mediaControls = null;

    BabatorViewHandler mBabatorViewHandler = null;
    BBIMAManager mAdManager;

    Uri initialUri;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_player);
        setRequestedOrientation(ActivityInfo.SCREEN_ORIENTATION_SENSOR);

        FloatingActionButton fab = (FloatingActionButton) findViewById(R.id.btn_show_recommendations);
        fab.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                mBabatorViewHandler.showRecommendationsView();
            }
        });
    }

    @Override
    protected void onResume() {
        super.onResume();
        if(mPlayer == null){
            mPlayer = (VideoView) findViewById(R.id.video_view);
            preparePlayer();
        }

        initializeBabator();
    }

    private void initializeBabator() {
        if(mBabatorViewHandler != null){
            mBabatorViewHandler.dispose();
        }

        mBabatorViewHandler = new BabatorViewHandler(this, mPlayer, this.getClass(), initialUri, true);
        mBabatorViewHandler.initialize("app_api_key");
        mBabatorViewHandler.setListener(new BabatorViewHandler.Listener() {
            @Override
            public void onVideoSelected(BabatorViewHandler handler, BBVideoParams videoParams) {

            }

            @Override
            public void onVideoAutoPlayed(BabatorViewHandler handler, BBVideoParams videoParams) {

            }
        });
        mBabatorViewHandler.getBabator().setOnBabatorAds(new OnBabatorAds() {
            @Override
            public boolean shouldLoadAd(String recommendationUrl) {
                loadAds(recommendationUrl);
                return true;
            }
        });

        loadAds(initialUri.toString());
    }

    public void preparePlayer() {
        mPlayer = (VideoView) findViewById(R.id.video_view);

        mPlayer.setVideoURI(initialUri);
        mPlayer.setOnInfoListener(new MediaPlayer.OnInfoListener() {
            @Override
            public boolean onInfo(MediaPlayer mp, int what, int extra) {
                Log.d("MediaPlayer info", "isPlaying -" + mp.isPlaying());
                return false;
            }
        });

        mPlayer.setOnPreparedListener(new MediaPlayer.OnPreparedListener() {
            @Override
            public void onPrepared(MediaPlayer mp) {
                mp.setOnVideoSizeChangedListener(new MediaPlayer.OnVideoSizeChangedListener() {
                    @Override
                    public void onVideoSizeChanged(MediaPlayer mp, int width, int height) {
                        if (mediaControls == null) {
                            mediaControls = new MediaController(VideoViewActivity2.this);
                        }

                        try {
                            mPlayer.setMediaController(mediaControls);
                            mediaControls.setAnchorView(mPlayer);

                        } catch (Exception e) {
                            Log.e(getClass().getSimpleName(), "Error" + e.getMessage());
                        }
                    }
                });
                mPlayer.start();
            }
        });
    }

    public void loadAds(String url) {
        mAdManager = new BBIMAManager(getApplicationContext(), url);
        mAdManager.setListener(mBabatorViewHandler.getBabator());
        ViewGroup adContainer = (ViewGroup) findViewById(R.id.adContainer);
        mAdManager.requestAds(mPlayer, getString(R.string.ad_tag_url), adContainer);
    }

    @Override
    protected void onPause() {
        super.onPause();
        mPlayer = null;
        if(mBabatorViewHandler != null){
            mBabatorViewHandler.dispose();
            mBabatorViewHandler = null;
        }
        if(mAdManager != null){
            mAdManager.dispose();
            mAdManager = null;
        }
    }

    @Override
    public void onBackPressed() {
        super.onBackPressed();
        mPlayer = null;
        if(mBabatorViewHandler != null){
            mBabatorViewHandler.dispose();
            mBabatorViewHandler = null;
        }
        if(mAdManager != null){
            mAdManager.dispose();
            mAdManager = null;
        }
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        if(mBabatorViewHandler != null){
            mBabatorViewHandler.dispose();
            mBabatorViewHandler = null;
        }
        if(mAdManager != null){
            mAdManager.dispose();
            mAdManager = null;
        }
    }
```