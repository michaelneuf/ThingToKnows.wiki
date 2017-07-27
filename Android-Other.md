## How to identify a device (Unique id)

> https://android-developers.googleblog.com/2011/03/identifying-app-installations.html

## How to hide keyboard
```java

private void hideKeyboard(View view) {
        InputMethodManager inputMethodManager = (InputMethodManager) getSystemService(Activity.INPUT_METHOD_SERVICE);
        inputMethodManager.hideSoftInputFromWindow(view.getWindowToken(), 0);
    }
```