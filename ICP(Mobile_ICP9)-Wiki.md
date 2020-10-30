## Overview
Create an app using Android Studio

* Install Android Studio https://developer.android.com/studio/index.html
* Install Java Development Kit (JDK) http://java.oracle.com/

## Task 1
* Create an application (Pizza Ordering App)
  * Create an order page with checked boxes
    * User can choose different types of toppings
    * After submitting order, it will auto-navigate user to order summary page
    * User can also send summary to email.

## GitHub Repository
* https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/tree/master/Mobile_ICP9

## Screenshot
## Task 1

* Main screen
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Mobile_ICP9/Documentation/pizzaapp.png?raw=true" width="20%">

* Check boxes for toppings choices
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Mobile_ICP9/Documentation/choices.png?raw=true" width="20%">

### Code Snippet (Quantity)

```
 public void increment(View view) {
        if (quantity < 100) {
            quantity = quantity + 1;
            display(quantity);
        } else {
            Log.i("MainActivity", "Please select less than one hundred pizza");
            Context context = getApplicationContext();
            String lowerLimitToast = getString(R.string.too_much_pizza);
            int duration = Toast.LENGTH_SHORT;
            Toast toast = Toast.makeText(context, lowerLimitToast, duration);
            toast.show();
            return;
        }
    }

    // checks if the quantity is greater than 0
    public void decrement(View view) {
        if (quantity > 1) {
            quantity = quantity - 1;
            display(quantity);
        } else {
            Log.i("MainActivity", "Please select at least one pizza");
            Context context = getApplicationContext();
            String upperLimitToast = getString(R.string.too_little_pizza);
            int duration = Toast.LENGTH_SHORT;
            Toast toast = Toast.makeText(context, upperLimitToast, duration);
            toast.show();
            return;
        }
```

* User can add the quantity
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Mobile_ICP9/Documentation/quantity.png?raw=true" width="20%">

### Code Snippets (Submit Order)
```
 public void submitOrder(View view){
        // gets the user's input
        EditText inputView = (EditText) findViewById(R.id.input);
        String userInputName = inputView.getText().toString();

        // checks if pepperoni is selected
        CheckBox pepperoni = (CheckBox) findViewById(R.id.checkPepp);
        boolean hasPepperoni = pepperoni.isChecked();

        // checks if ham is selected
        CheckBox ham = (CheckBox) findViewById(R.id.checkHam);
        boolean hasHam = ham.isChecked();

        // checks if peppers is selected
        CheckBox peppers = (CheckBox) findViewById(R.id.checkPeppers);
        boolean hasPeppers = peppers.isChecked();

        // checks if pineapple is selected
        CheckBox pineapple = (CheckBox) findViewById(R.id.checkPineapple);
        boolean hasPineapple = pineapple.isChecked();

        Intent intent = new Intent(MainActivity.this, SummaryActivity.class);
        intent.putExtra("summary", createOrderSummary(userInputName, hasPepperoni, hasHam, hasPeppers, hasPineapple));

        startActivity(intent);
    }
```

### Code Snippets (Order summary)

```
 private String createOrderSummary(String userInputName, boolean hasPepperoni, boolean hasHam, boolean hasPeppers,  boolean hasPineapple) {
        String orderSummaryMessage = getString(R.string.order_summary_name, userInputName) + "\n" +
                getString(R.string.order_summary_pepperoni, boolToString(hasPepperoni)) + "\n" +
                getString(R.string.order_summary_ham, boolToString(hasHam)) + "\n" +
                getString(R.string.order_summary_peppers, boolToString(hasPeppers)) + "\n" +
                getString(R.string.order_summary_pineapple, boolToString(hasPineapple)) + "\n" +
                getString(R.string.order_summary_quantity, quantity) + "\n" +
                getString(R.string.order_summary_total, calculatePrice(hasPepperoni, hasHam, hasPeppers, hasPineapple)) + "\n" +
                getString(R.string.thank_you);
        return orderSummaryMessage;
    }
```

* User can review order summary
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Mobile_ICP9/Documentation/summary.png?raw=true" width="20%">

### Code Snippets (Email)

```
 public void sendEmail(View view) {
        Log.i("Send email", "");

        Intent intent = new Intent(Intent.ACTION_SEND);
        intent.setType("text/plain");
        intent.putExtra(Intent.EXTRA_EMAIL, new String[]{"zxy@email.com"});
        intent.putExtra(Intent.EXTRA_SUBJECT, "Pizza Ordering App's Order");

        String summary = getIntent().getExtras().getString("summary");
        intent.putExtra(Intent.EXTRA_TEXT, summary);

        if (intent.resolveActivity(getPackageManager()) != null) {
            startActivity(intent);
        }
    }
```

* User can email their order summary to themselves or others
<img src="https://github.com/lvp4b/CS490-Web-and-Mobile-Programming/blob/master/Mobile_ICP9/Documentation/email.png?raw=true" width="20%">

## Source
* https://developer.android.com/studio/index.html
* https://developer.android.com/training/basics/firstapp/
* http://java.oracle.com/