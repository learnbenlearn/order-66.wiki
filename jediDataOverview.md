[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/jediDataOverview)

This component instantiates jediFilters and jediTable.

**Component Bundle**

* jediDataOverview.cmp
* jediDataOverviewController.js
* jediDataOverviewHelper.js

**Children Components**

* [jediFilters](https://github.com/learnbenlearn/order-66/wiki/jediFilters)
* [jediTable](https://github.com/learnbenlearn/order-66/wiki/jediTable)

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| rank | String | "" |
| eliminated | String | "" |
| planet | String | "" |

**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| filterChange | c:filterSelect | handleFilterChange |
| filterResetEvt | c:filterReset | handleFilterReset |

**jediDataOverviewHelper.js Functions**

* handleRankChange handles the selection of a rank and updates rank
* handleEliminatedChange handles the selection of an elimination status and updates eliminated
* handlePlanetChange handles the selection of a planet and updates planet
* handleFilterReset handles the selection of the reset button and resets rank, eliminated, and planet to empty strings