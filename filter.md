[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/filter)

This component contains a filter to display only Jedi of a certain rank, Jedi on a particular planet, or Jedi who have either been eliminated or are still living in jediTable.

**Component Bundle**

* filter.cmp
* filterController.js
* filterHelper.js

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| options | String[] | |
| chosenOption | String | |
| whatFilter | String | |

**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| init | {!this} | doInit |
| change | {!v.chosenOption} | fireChangeEvt |

**Events Fired**

| name | type |
| ---- | ---- |
| filterChange | c:filterSelect |

**filterHelper.js Functions**

* populateEliminated is a function that sets the values for options to true and false
* populatePlanets is a function that retrieves all planets in the database from the populatePlanets() method of the Apex controller and stores the returned value in planetOptions
* populateRank is a function that retrieves the available Jedi ranks from the getRanks() method of the Apex controller and assigns the returned value to options
* fireChangeEvt is an event handler that fires the filterSelect event when a different rank, planet, or eliminated status is selected

**Apex Controller**

* [Order66Controller](https://github.com/learnbenlearn/order-66/wiki/Order66Controller)