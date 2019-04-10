## Part 1 : SplashScreen

- We remove ActionBar <br/>
> Go to styles.xml and do `NoActionBar`

- Create background for SplashScreen <br/>
> Create background.xml. Use layer-list and create two items. One for background color and other for logo

- Set background for SplashScreen <br/>
> We cannot directly set the background. We need to create a seperate theme for SplashActivity.java
> Create a style named 'SplashTheme' and in it and an item called 'windowBackground'
> Now go to Manifest.xml and set the theme for SplashActivity.java

- Timer for SplashScreen <br/>
> In SplashActivity.java, in onCreate() method : `SystemClock.sleep()`
