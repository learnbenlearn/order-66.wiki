# [Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/newJedi)

This component holds a <lightning:recordForm> to insert a new Jedi into the database.

**Component Bundle**

* newJedi.cmp
* newJediController.js
* newJediHelper.js

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| fields | String[] | ['Name', 'Rank__c', 'Race__c', 'Planet__c', 'Number_of_Hands__c', 'Gender__c', 'Eliminated__c'] |

**Events Fired**

| name | type |
| ---- | ---- |
| jediCreatedEvt | c:jediCreated |

**rankFilterHelper.js Functions**

* fireEvents fires a toast to communicate that the Jedi has been created and fires jediCreated to notify the rest of the app of the same