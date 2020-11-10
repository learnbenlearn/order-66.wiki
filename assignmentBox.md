[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/assignmentBox)

This component uses Lightning Data Service to update the assigned eliminator for a particular Jedi.

**Component Bundle**

* assignmentBox.cmp
* assignmentBoxController.js
* assignmentBoxHelper.js


**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| selectedJedi | String | |
| displayedJedi | Jedi__c | |
| userList | String[] | |
| chosenUser | String | |
| toggle | Boolean | false |
fields | String[] | ['Name', 'Planet__r.Name', 'Gender__c', 'Race__c', 'Rank__c', ' Assigned_To__c'] |


**Event Handlers**

| name | value | action |
| ---- | ----- | ------ |
| init | {!this} | getEligibleUsers |
| change | {!v.selectedJedi} | handleChange |

**rankFilterHelper.js Functions**

* getEligibleUsers invokes the Apex controller's getUsers() function to retrieve all users with the Lord Vader or Bounty Hunter profiles and assign them to the userList attribute
* saveAssignment invokes the setAssignment() method from the Apex controller to update the Jedi record with the chosen eliminator and hten displays a toast when successful
* handleChange reloads the record when a different Jedi is selected

**Apex Controller**

* [Order66Controller](https://github.com/learnbenlearn/order-66/wiki/Order66Controller)