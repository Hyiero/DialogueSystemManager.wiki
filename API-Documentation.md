# Dialogue System Manager

* **`StartDialogueForNpc(string nameOfNpc)`** -  Will fire up the dialogue system, searching through the conversations for those which have the starter property the same name as the string passed in. Once found it will pull back the conversations for that NPC in order by conversation ID and load the first conversation that is not locked and has not been completed into the dialogue view. If neither of those are true it will pull repeatable dialogue back, if you have more than one conversation set as repeatable it will randomly select the dialogue to pull back. If all of these conditions fall through then the dialogue system will not kick off the dialogue view.

* **`DialogueSystemIsActive()`** - Will return a true if the dialogue system is currently displaying the dialogue view.

* **`UnlockConversationsByPhase(int phaseNum)`** - Will unlock every conversation in the system that is set to the phase number passed in.

* **`UnlockConversationsForNPCByPhase(string nameOfNpc, int phaseNum)`** - Will unlock the conversations that were set to the phase number passed in for the given NPC.

