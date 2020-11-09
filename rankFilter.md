[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/rankFilter)

This component contains a filter to display only Jedi of a certain rank in jediTable.

**Component Bundle**

* rankFilter.cmp
* rankFilterController.js
* rankFilterHelper.js

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| rankOptions | String[] | |
| chosenRank | String | |

**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| init | {!this} | doInit |
| change | {!v.chosenRank} | fireChangeEvt

**Events Fired**

| name | type |
| ---- | ---- |
| rankChange | c:filterSelect |

**rankFilterHelper.js Functions**

* populateRank is a function that retrieves the available Jedi ranks from the getRanks() method of the Apex controller and assigns the returned value to rankOptions
* fireChangeEvt is an event handler that fires the filterSelect event when a different rank is selected

**Apex Controller**

* [Order66Controller](https://github.com/learnbenlearn/order-66/wiki/Order66Controller)