[Source](https://github.com/learnbenlearn/order-66/tree/master/force-app/main/default/aura/executeOrder66)

This component holds buttons to play audio of Emperor Palpatine telling Commander Cody to execute Order 66.

**Component Bundle**

* executeOrder66.cmp
* executeOrder66Controller.js
* executeOrder66Helper.js

**Attributes**

| name | type | default |
| ---- | ---- | ------- |
| soundRenderer | Boolean | false |

**executeOrder66Helper.js Functions**

* executeOrder66 is a function to set the value of the attribute that is data bound to the <aura:if> to true, thereby playing the audio
* reset is a function to set the value of the attribute that is data bound to the <aura:if> to false, allowing the audio to be played again 

