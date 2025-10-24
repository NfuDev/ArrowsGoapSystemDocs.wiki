in this page we will take deeper look on how the plugin in unreal is working and stuff you should know about the system and other important terms

# Terms
> **Fact** :
  _a fact is a state of a goap tag known for the agent or in the world state_

> **World State** : 
  _is a global list of facts that are shared between agents so they can plan taking in mind other agents results from what they did._

> **Precondition** : 
  _this is a condition that is required for specific action to be valid for execution, the actions needs a fact or a world state to satisfies this condition_
  _or another action's effect to do so._

> **Effect** : 
  is an effect that is applied to a fact to change it's state, actions are linked with effects VS preconditions to create the plans