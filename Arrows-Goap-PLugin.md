in this page we will take deeper look on how the plugin in unreal is working and stuff you should know about the system and other important terms

# Terms
> **Fact** :
  _a fact is a state of a goap tag known for the agent or in the world state_
this is the facts list for the example agent
<img width="615" height="264" alt="image" src="https://github.com/user-attachments/assets/cf876ad7-5cef-4c18-ac98-62e0d6f2dd0d" />


> **World State** : 
  _is a global list of facts that are shared between agents so they can plan taking in mind other agents results from what they did._

> **Precondition** : 
  _this is a condition that is required for specific action to be valid for execution, the actions needs a fact or a world state to satisfies this condition_
  _or another action's effect to do so._

> **Effect** : 
  _is an effect that is applied to a fact to change it's state, actions are linked with effects VS preconditions to create the plans_

> **Goal** :
  _a goal is a fact that has a priority and a priority provider function to update this goal importance during gameplay, the goal represent a part of a desired world state._

<img width="647" height="91" alt="image" src="https://github.com/user-attachments/assets/b1044e6f-af2f-45bd-b11d-1361abce9ecf" />

like the agent will calculate the not hungery goal by calculating the health maybe seeing if the health is below certain amount then it is considered hungery or even if the agent has a hunger stats , also you take in mind other goals too at this stage since so that it weight the options it has and choose wisely , let's say hungery is true but the health amount can let the agent to live for another 5 minutes and also the enemy is close (the player at this moment) at this case running from the player has higher priority, and so on.

***
# Assets

## 1- Goap Brain component : 
<img width="82" height="139" alt="image" src="https://github.com/user-attachments/assets/0925d334-2ed9-4b75-a206-1a1d5b3bec6f" />

the brain asset holds the initial informations the agents knows and also contains the planning logics and stores the available actions that this agent can preform.
<img width="625" height="776" alt="image" src="https://github.com/user-attachments/assets/b60809f7-bd34-478e-8091-3d4c63c91fa1" />

1- first we have the self facts , this is a list of facts that is used to decide what action we can do at that state of the game and each action when finished will update this facts by it's effects.

2- list of goals and their initial priority and the priority provider function reference to update the goal priority at runtime so the agent behave in a responsive way.

3- list of available actions and those actions has preconditions and effects you define so that the agent knows how to chain them in a plan to achieve a goal.

4- the brain frequency is how frequent the brain will try to plan , you can also stop this from the options below and call the plan request manually if you want to be more precise about this. , note that you can learn actions at runtime by calling learn action and also you can add and remove them and add or remove goals according to the gameplay.

5- allow visualization will let you see some debug information in the viewport.

6- planner settings 
<img width="659" height="503" alt="image" src="https://github.com/user-attachments/assets/7df42bf9-ad73-4000-ac6e-4f2096592567" />

 a- on goal change behavior defines what happens if the goal changed while a current plan is running , there are three options (cancel plan immediately, wait for the current action to finish and wait for the plan to finish) then plan for the new goal.
 b- planning method, here we have two ways of representing world state and algorithms of chaining actions , the first one is using _**structs and A***_ to find the plan the second way is the _**bit-set planning**_  which is meant for performance, still under development so use wisely.

 c- max plans number , for each goal we generate multiple plans if there are and try them one by one until one of them achieves the goal, they are ordered by cost from low to high.

 d- action editor , this part here is a way to tweak the used actions assets in the available actions list directly from the brain so you don't have to jump between different assets while setting up the system.

## 2- Action Asset : 
this asset holds the logics for the action what to do and how to do it , it has couple of events to use : 
<img width="840" height="480" alt="image" src="https://github.com/user-attachments/assets/ff628fef-35d9-46d3-b64f-ef7f367d3ed3" />

each one of those is called in the proper time for you to put your logics here , same as the state tree states assets or the behavior tree tasks assets.

# Brain Inspector 
<img width="1101" height="806" alt="image" src="https://github.com/user-attachments/assets/0089feae-5911-4001-9e63-c206c95cad52" />

this tool is used to debug the brain asset, it shows the self facts and the goals , the generated plans and the plans history 

where the history will show you all plans the agent did and if they failed it will show logs about that , this log is passed from your actions when you call finish action if succeeded or failed you pass a message for the debugger to show on the action node for context.

it also shows a graph of nodes showing how the plan is generated and what action satisfied what action and which world state and so on. more on this in the dedicated page for the brain inspector.

also it has an offline planner to test cases you make by hand to see what the agent will do if that was a game case to spot places where the agent fails to make plans so you know what actions needed to account for this , we have this thing called common sense action which is meant to be a way to fix small states that are not true for a plan that is almost valid but that state is not true , then a common sense action is selected to do that , like equip a weapon is needed to fight the player , this action is common sense it doesn't require any world state this action will make sure if the agent has the weapon unequipped to equip it and so on.