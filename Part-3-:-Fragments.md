- To hold SignUp and SignIn Fragments
> In RegisterActivity.java, both fragments are to be held. In the activity_register.xml we create FrameLayout which acts a container for Fragments.

- The setFragment() method in RegisterActivity.java
> We by default set SignInFragment.java as default when RegisterActivity.java is created. Pass `new SignInFragment()` as parameter and create `setFragment()` method which takes the `Fragment fragment` as input. Do `FragmentTransaction`, then `replace` and then `commit`.