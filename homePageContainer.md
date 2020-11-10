[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/homePageContainer)

This component acts as a container for all components displayed on the home page of the Order 66 app.

**Component Bundle**

* homePageContainer.cmp
* homePageContainerController.js
* homePageContainerHelper.js

**Children Components**

* [assignmentBox](https://github.com/learnbenlearn/order-66/wiki/assignmentBox)
* [executeOrder66](https://github.com/learnbenlearn/order-66/wiki/executeOrder66)
* [jediDataOverview](https://github.com/learnbenlearn/order-66/wiki/jediDataOverview)
* [newJedi](https://github.com/learnbenlearn/order-66/wiki/newJedi)
* [newPlanet](https://github.com/learnbenlearn/order-66/wiki/newPlanet)
* [order66Pic](https://github.com/learnbenlearn/order-66/wiki/order66Pic)

**Interfaces Implemented**

* force:appHostable
* flexipage:availableForAllPageTypes

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| chosenJedi | String | "" |
| showAssigned | Boolean | false |

**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| jediSelectEvt | c:jediSelected | handleJediSelect

**homePageContainerHelper.js Functions**

* handleJediSelect is an event handler that updates chosenJedi and showAssigned when a new Jedi is selected from the table