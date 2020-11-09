# Methods

**getJedi**
* **Return Type:** List<Jedi__c>

* **Purpose:** Retrieves information about all Jedi for display in jediTable Aura component

**getRanks**
* **Return Type:** List<String>

* **Purpose:** Retrieves all Jedi ranks for display in rankFilter Aura component

**getUsers**
* **Return Type:** List<User>

* **Purpose:** Returns all users with the Lord Vader or Bounty Hunter profiles to assignmentBox Aura component to assign a Jedi to be eliminated

**setAssignment**
* **Return Type:** void

* **Parameters:** jediId (String), chosenUser (String)

* **Purpose:** Called by assignmentBox Aura component to update Jedi record with new eliminator