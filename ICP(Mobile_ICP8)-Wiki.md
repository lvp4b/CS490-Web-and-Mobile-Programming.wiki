## Overview
Introduction to mobile development using Android Studio

* Install Android Studio https://developer.android.com/studio/index.html
* Install Java Development Kit (JDK) http://java.oracle.com/

** Note **
* I had some problems using certain Emulator
  * (Could be due to computer specs, so I had to use API 29 or lower and android operating system)
  * Used an Android phone
    * If you use an Android device, you will have to use developer mode in order to do USB debugging and such
* Latest Android Studio version is slower than previous version I used.

## Task 1
* Create a simple login application that allows the user to login and logout
  * Create a login button on the login page
    * When user clicked the button, the screen will navigate to another page
    * Display alert if invalid email/password field is incorrect/empty
  * Create a logout button on the second screen
    * When user clicked the button, it will navigate the user back to the login screen

## GitHub Repository
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Mobile_ICP8/Source/LoginApplication

## Screenshot
## Task 1
* Login screen with login button
* Code Snippet (Login)

```
protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button login = findViewById(R.id.login);

        final EditText usernameInput = findViewById(R.id.username);
        final EditText userPasswordInput = findViewById(R.id.password);

        login.setOnClickListener(v -> {
            String username = usernameInput.getText().toString();
            String password = userPasswordInput.getText().toString();

            // Checks for valid inputs and directs to view page
            if (!username.isEmpty() && !password.isEmpty()) {
                if (username.equals("Admin") && password.equals("Admin")) {
                    Intent redirect = new Intent(MainActivity.this, ViewActivity.class);
                    startActivity(redirect);
                }
                else {
                    // Display alert message
                    new AlertDialog.Builder(MainActivity.this)
                        .setMessage("Invalid Username or Password")
                        .setCancelable(true)
                        .setPositiveButton(
                                "OK", (dialog, id) -> dialog.cancel())
                        .show();

                }
            }
        });
    }
```
* Main screen
<img src="https://i.imgur.com/KOYcnl3.png" width="20%">

* Display alert dialog
<img src="https://i.imgur.com/zyI58Ui.png" width="20%">

* Second screen after signing in
* Code Snippet (Logout)
```
public class ViewActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_view);

        Button logout = findViewById(R.id.logout);

        //Prompt user for confirmation
        logout.setOnClickListener(v -> {
            new AlertDialog.Builder(this)
                .setTitle("Logging out")
                .setMessage("Are you sure you want to exit?")
                // Redirects user to login screen    
                .setPositiveButton("Yes", (dialog, which) -> {
                    Intent redirect = new Intent(ViewActivity.this, MainActivity.class);
                    startActivity(redirect);
                    finish();
                // Returns user to current screen    
                }).setNegativeButton("No", null).show();
        });
    }
}
```

* Welcome screen with logout button
<img src="https://i.imgur.com/AJgsunp.png" width="20%">

* Ask user if they want to logout
<img src="https://i.imgur.com/onmKmbc.png" width="20%">

## Source
* https://developer.android.com/studio/index.html
* https://developer.android.com/training/basics/firstapp/
* http://java.oracle.com/