# Log In with Twitter

TwitterCore provides Log In with Twitter. This feature enables
application users to authenticate with Twitter. Before using this feature, ensure that "Sign in with Twitter" is enabled for your Twitter app (<https://apps.twitter.com>).

When attempting to obtain an authentication token, TwitterCore will use
the locally installed Twitter app to offer a single sign-on experience.
If TwitterCore is unable to access the authentication token through the
Twitter app, it falls back to using a web view to finish the OAuth
process.

The simplest way to authenticate a user is using `TwitterLoginButton`.
Inside your layout, add a Login button with the following code:

``` sourceCode xml
<com.twitter.sdk.android.core.identity.TwitterLoginButton
     android:id="@+id/login_button"
     android:layout_width="wrap_content"
     android:layout_height="wrap_content" />
```

This will render a button that looks like:

![image](_static/signin-with-twitter.png)

## Log In Button

In the Activity or Fragment that displays the button, you need to create
and attach a `Callback` to the Login Button.

``` sourceCode java
import com.twitter.sdk.android.core.Callback;
import com.twitter.sdk.android.core.Result;
import com.twitter.sdk.android.core.TwitterException;
import com.twitter.sdk.android.core.TwitterSession;
import com.twitter.sdk.android.core.identity.TwitterLoginButton;
...

loginButton = (TwitterLoginButton) findViewById(R.id.login_button);
loginButton.setCallback(new Callback<TwitterSession>() {
   @Override
   public void success(Result<TwitterSession> result) {
       // Do something with result, which provides a TwitterSession for making API calls
   }

   @Override
   public void failure(TwitterException exception) {
       // Do something on failure
   }
});
```

### Pass the Activity's Result Back to the Button

Next, pass the result of the authentication Activity back to the button:

``` sourceCode java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);

    // Pass the activity result to the login button.
    loginButton.onActivityResult(requestCode, resultCode, data);
}
```

<div class="note">

<div class="admonition-title">

Note

</div>

If using the TwitterLoginButton in a Fragment, use the following steps
instead.

</div>

Inside the Activity hosting the Fragment, pass the result from the
Activity to the Fragment.

``` sourceCode java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);

    // Pass the activity result to the fragment, which will then pass the result to the login
    // button.
    Fragment fragment = getFragmentManager().findFragmentById(R.id.your_fragment_id);
    if 
```