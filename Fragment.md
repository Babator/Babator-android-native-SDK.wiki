<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

## Using Babator Fragment

### Overview

Babator Fragment is an android Fragment holding an android RecyclerView with a list of Babator players.
You can simply add this fragment to your native app, and instantly have a Video section.
All you need to do is commit BabatorTimeLineFragment to a container.
Now sit back and relax. let us do the rest for you.<br />

(Note: This module is available as of SDK version 0.4.0.1)


### Imports
```
import com.babator.babatorui.babatorFragment.BabatorTimeLineFragment;
```

### Adding BabatorTimeLineFragment:
```
BabatorTimeLineFragment newFragment = BabatorTimeLineFragment.newInstance(YOUR_API_KEY, NUM_OF_ITEMS);
        getSupportFragmentManager().beginTransaction().replace(R.id.flFragments, newFragment).commit();
```

### Adding App specific button and Intent:
Each card in BabatorTimeLineFragment has an App specific button. you can set its drawable object and intent object for its onClick action
```
newFragment.setAppSpecificButton(new Intent(Intent.ACTION_VIEW).setData(Uri.parse("http://www.example.com")), getResources().getDrawable(R.drawable.ic_comment_black_48dp));
```

### Set App specific button visibility:
Each card within BabatorTimeLineFragment has an app specific button. you can set this button visibility
```
newFragment.setAppSpecificButtonVisibility(false);
```

### Set ‘Share’ button visibility:
Each card within BabatorTimeLineFragment has a 'Share' button to share the video url. you can set this button visibility
```
newFragment.setShareButtonVisibility(false);
```

### Format RecyclerView
To set RecyclerView header UI (Text value, color and size) register a listener:
```
newFragment.setFragmentHeaderUIListener(new BabatorTimeLineFragment.FragmentHeaderUIListener() {
            @Override
            public String getListHeaderText() {
                return "MY HEADER TEXT";
            }

            @Override
            public int getListHeaderTextColor() {
                return Color.BLUE;
            }

            @Override
            public float getListHeaderTextSize() {
                return 12;
            }
        });
```

### Format RecyclerView cards
Each item within the list is a Card. each card has a title and a description of the video.
You can set the cards title text color and text size.
You can set the cards description text color and text size.
To set RecyclerView card UI register a listener:

```
newFragment.setFragmentCardUIListener(new BabatorTimeLineFragment.FragmentCardUIListener() {
            @Override
            public int getCardTitleTextColor() {
                return Color.YELLOW;
            }

            @Override
            public int getCardTitleTextSize() {
                return 30;
            }

            @Override
            public int getCardDescriptionTextColor() {
                return Color.BLACK;
            }

            @Override
            public int getCardDescriptionTextSize() {
                return 12;
            }

            @Override
            public boolean getShareButtonVisibility() {
                return true;
            }

            @Override
            public boolean getAppSpecificButtonVisibility() {
                return true;
            }
        });
```

#### Set video controls counter type
VIDEO_TIME_LEFT: counter of the video controls can count down the time left for the video.
VIDEO_TOTAL_TIME: counter of the video controls will display the total length of the video.
```
setVideoControlsCounterType(BabatorTimeLineFragment.VideoControlsCounterType);
```


[See Basic Demo](https://github.com/Babator/android-demo-app)
