[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/jediTable)

This component displays all Jedi that fit the selected filters in a table.

**Component Bundle**

* jediTable.cmp
* jediTableController.js
* jediTableHelper.js

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| data | Object | |
| columns | List | |
| masterData | Object | |
| selectedRank | String | "" |
| selectedEliminated | String | "" |
| selectedPlanet | String | "" |


**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| init | {!this} | doInit |
| change | {!v.selectedRank} | handleChangeRank |
| change | {!v.selectedEliminated} | handleChangeEliminated | 
| change | {!v.selectedPlanet} | handleChangePlanet |
| | | handleJediCreated |
| change | {!v.masterData} | handleChangeMasterData |

**Events Fired**

| name | type |
| ---- | ---- |
| jediSelectEvt | c:jediSelected |
| filterResetEvt | c:filterReset

**jediTableHelper.js Functions**

* populateTable is a function that sets the column labels and types, as well as making the initial retrieval of all Jedi from the server
* handleChangeMasterData is a function that reacts to a new Jedi being created through newJedi by calling the server to retrieve an updated list of all Jedi
* handleChangeRank is a function that reacts to a change in the rank filter and invokes filterRank, filterPlanet, filterEliminated, and resetTable
* handleChangePlanet is a function that reacts to a change in the planet filter and invokes filterRank, filterPlanet, filterEliminated, and resetTable
* handleChangeEliminated is a function that reacts to a change in the eliminated filter and invokes filterRank, filterPlanet, filterEliminated, and resetTable
* filterRank is a function that removes Jedi from the table so that only those who have the selected rank remain
* filterPlanet is a function that removes Jedi from the table so that only those who are on the selected planet remain
* filterEliminated is a function that removes any Jedi from the table that either have or have not been eliminated, depending on the filter configuration chosen
* fireJediSelected is a function that fires the jediSelected event when a Jedi is chosen from the table
* resetTable is a function that sets the selected row to a null row because <lightning:dataTable> is sensitive
* resetFilters is a function that resets the table so that all Jedi are shown without any filters

**Apex Controller**
* [Order66Controller](https://github.com/learnbenlearn/order-66/wiki/Order66Controller)