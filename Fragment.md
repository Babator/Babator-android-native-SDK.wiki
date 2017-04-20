<img src="http://www.babator.com/wp-content/uploads/2016/03/logo.png" alt="Babator Icon" />

## Using Babator Fragment

### Overview

Babator Fragment is an android Fragment holding an android RecyclerView with a list of Babator players.
You can simply add this fragment to your native app, and instantly have a Video section.
All you need to do is commit BabatorFragment to a container.
Now sit back and relax. let us do the rest for you.<br />

(Note: This module is available as of SDK version 0.4.0.1)


### Imports
```
import com.babator.babatorui.babatorFragment.BabatorFragment;
```

### Adding BabatorFragment:
```
BabatorFragment newFragment = BabatorFragment.newInstance(YOUR_API_KEY, INTEGER_OF_LIST_SIZE);
getSupportFragmentManager().beginTransaction().replace(R.id.flFragments, newFragment).commit();
```

### Adding App specific button and Intent:
Each card in BabatorFragment has an App specific button. you can set its button drawable object and intent for its onClick action
```
newFragment.setAppSpecificButton(new Intent(Intent.ACTION_VIEW).setData(Uri.parse("http://www.example.com")), getResources().getDrawable(R.drawable.ic_comment_black_48dp));
```

[See Basic Demo](https://github.com/Babator/android-demo-app)
