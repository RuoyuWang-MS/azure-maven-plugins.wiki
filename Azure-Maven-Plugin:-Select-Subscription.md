## `azure:select-subscription`

-  A plugin goal providing an ability to set the active subscription, if you use service principal, or your account have only one subscription, you may ignore this goal. Otherwise you might need to specify the active subscription.
- If you run `azure:select-subscription` without specifying the *subscription* argument, all selectable subscriptions will be listed(with a *star* mark on the current active subscription), you can then set the active subscription by the *index* value before subscription, or press `ctrl+c` to escape if you just want to get the current active subscription.
```bash
mvn azure:select-subscription
mvn azure:select-subscription -Dsubscription=<put your subscription guid or name here>
```