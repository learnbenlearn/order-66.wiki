[Source](https://github.com/learnbenlearn/order-66/blob/master/force-app/main/default/aura/jediSelected/jediSelected.evt)

This component event is fired when a user selects a Jedi in the Jedi table and propagates the Id of the chosen Jedi. This Id is then used in a force:recordData component in the assignmentBox Aura component.

## Parameters

| name | type | default |
| ---- | ---- | ------- |
| jediId | String | |