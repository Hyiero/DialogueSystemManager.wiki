# Dialogue System Manager

In order to make any of these calls include **`using DialogueSystemManager;`** at the top of the script you wish to make the call from and then preface the calls with DialogueSystemManager.Instance

* **`StartDialogueForNpc(string nameOfNpc)`** -  Will fire up the dialogue system, searching through the conversations for those which have the starter property the same name as the string passed in. Once found it will pull back the conversations for that NPC in order by conversation ID and load the first conversation that is not locked and has not been completed into the dialogue view. If neither of those are true it will pull repeatable dialogue back, if you have more than one conversation set as repeatable it will randomly select the dialogue to pull back. If all of these conditions fall through then the dialogue system will not kick off the dialogue view.

* **`DialogueSystemIsActive()`** - Will return a true if the dialogue system is currently displaying the dialogue view.

* **`UnlockConversationsByPhase(int phaseNum)`** - Will unlock every conversation in the system that is set to the phase number passed in.

* **`UnlockConversationsForNPCByPhase(string nameOfNpc, int phaseNum)`** - Will unlock the conversations that were set to the phase number passed in for the given NPC.

# Actions Taken Manager

This is empty to begin with except for a couple of generic delegate handlers for events. This is the only script in the Dialogue System Manager you will be editing. As you add ActionsTaken to your responses you will want to add that action as a method in this script. Then create an event at the top to be dispatched. Inside of wherever you want to hear this event type **`ActionsTakenManager.Instance.eventname+=MethodToCallInScript`**

You will find a tutorial video explaining this system in depth here.