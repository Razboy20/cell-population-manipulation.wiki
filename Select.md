`<new population name> = select([<population name>, ] <conditions>)`
***
Selects a population from another population (or the main board if not specified) using the conditional arguments provided. (See [Conditions](Home#Conditions).)

**Examples:**
*  `groupA = select(a == b)` Where a population called `groupA` is created where the cells in it are the same distance away from leader cell `a` and cell `b`.  
* `groupB = select(groupA, a == b)` Where a population called `groupB` is created where the cells in it are the same distance away from leader cell `a` and cell `b` **AND** are part of population `groupA`. 