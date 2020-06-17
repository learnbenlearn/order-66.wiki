[Source](https://github.com/learnbenlearn/order-66/blob/master/force-app/main/default/aura/jediCreated/jediCreated.evt)

This application event is fired when a user creates a new Jedi from the New Jedi tab. It doesn't propagate any information, rather it serves to notify the jediTable Aura component that it should make a call to the server to get the new Jedi data and add them to the table.