[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/planetFilter)

This component contains a filter to display only Jedi who are on a particular planet in jediTable.

**Component Bundle**

* planetFilter.cmp
* planetFilterController.js
* planetFilterHelper.js

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| planetOptions | String[] | |
|chosenPlanet | String | |

**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| init | {!this} | doInit |
| change | {!v.chosenPlanet} | fireChangeEvt |

**Events Fired**

| name | type |
| ---- | ---- |
| planetChange | filterSelect |

**planetFilterHelper.js Functions**

* populatePlanets retrieves all planets in the database from the populatePlanets() method of the Apex control and stores the returned value in planetOptions
* fireChangeEvt is an event handler that fires the filterSelect event when a different planet is selected

**Apex Controller**

* [Order66Controller](https://github.com/learnbenlearn/order-66/wiki/Order66Controller)