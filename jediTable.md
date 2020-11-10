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

* populateTable
* handleChangeMasterData
* handleChangeRank
* handleChangePlanet
* handleChangeEliminated
* filterRank
* filterPlanet
* filterEliminated
* fireJediSelected
* resetTable
* resetFilters

**Apex Controller**
* [Order66Controller](https://github.com/learnbenlearn/order-66/wiki/Order66Controller)