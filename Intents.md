# Integration using Intents
Integrating using intents is easy. All you need is to add you SDK into your application, and create an intent with the XXX model. 
Here's a sample:

```java
Intent intent = new Intent();
        intent.setComponent(new ComponentName(PACKAGE_NAME, ACTIVITY_NAME))
                .setFlags(Intent.FLAG_ACTIVITY_NEW_TASK | Intent.FLAG_ACTIVITY_CLEAR_TASK)
                .setAction(ACTION_PAYMENTS)
                .putExtra(KEY_TICKET, VAL_TICKET)
                .putExtra(KEY_BROADCAST_ACTION_NAME, VAL_BROADCAST_ACTION_NAME);
                startActivity(intent);
```