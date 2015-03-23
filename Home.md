# YukonTR Sports League Scheduler Users Guide
YukonTR Sports League Scheduler supports both Round-Robin League and Tournament Schedules.
## Round-Robin League Scheduling Features
1. Supports Irregular Field Schedule availability (temporary closures, non-regular hours)
2. Scheduler preference support, with priorities.
3. Scheduling conflict avoidance, with priorities.
4. Field affinity for teams.

## Tournament Scheduling Features
1. Supports Irregular Field Schedule availability (temporary closures, non-regular hours)
2. Single, Double, Consolation Bracket-style tournaments.

  a. Single Elimination - A team is out of the tournament if it loses once.  Winners continue playing into subsequent rounds.  Final two winners plays in a championship match.  The losers from the semi-final round may play for 3rd place.

  b. Double Elimination - Each team continues to play until it loses twice.  Winners continue playing in subsequent rounds in the 'winners' bracket.  Losers of a match move to the 'losers' bracket and play in elimination rounds (a team is out of the tournament if they lose a second time.)  The winner of the 'losers' bracket meets the winner of the 'winners' bracket in the championship match.  3rd place is automatically determined as the loser of the final found in the 'losers' bracket.

  c. Consolation (Modified double elimination).  Identical to the Double Elimination format, except the winner of the 'losers' bracket does not play the winner of the 'winners' bracket.  The winner of the 'winners' bracket is determined overall champion, and the winner of the 'losers' bracket is determined to be second (or merely the consolation round champion).

3. World-Cup Style Tournaments (Round-Robin preliminary rounds followed by Elimination)

### Tournament Configuration
Configuration  through either 'Advanced' or 'Step-by-Step' is provided.

#### Advanced Configuration

##### Division Configuration
* Select Configuration->Division Info->Tournament Format->Create New Tournament Division Info.
* Specify name for list of divisions, and number of divisions.  Press Keyboard Enter after entering number.
* In table, specify identifying parameters for divisions.  Age, Gender are the default identifying parameters, but any string can be substituted.
* Specify total number of teams
* (Only applicable for World Cup style tournaments) How many days should be allocated for each team to complete the round robin portion of the tournament.
* Inter-Game Interval:  The time between matches on a given field.  Needs to always be longer than the match length, but should take into account any half-time type of breaks, and also time required for two teams to move off of the playing field, and the other competing teams to move in and complete and required pre-game warm-ups.
* Per-team Minimum Gap (minutes).  Specify the minimum amount of time (in minutes) that should be provided for each team between the end of one match and the start of their subsequent game in the tournament.
* Elimination Type (Enter S, D, C) - Indicates type of the Elimination format for the tournament. S for single elimination, D for double elimination, C for consolation (modified double).  See above for definitions.
* Generate 3rd Place Match (Enter Y or N).  Only applicable for Single Elimination format.  Indicate whether 3rd match should be generated or not.
* Select 'Update Division Info' button above grid to save all configuration information to the backend server.

##### Field Configuration
* Select Configuration->Specify Fields->Create New Field List
* Specify name for list of fields, and number of fields.  Press Keyboard Enter after entering number.
* Select Schedule Type (For Tournaments, Select Tournament radio button)
* Table Entries:
  * Field Name
  * Primary Use: Ensure Division List is selected form 'Select Division List' dropdown box.  Click on 'Primary Use' cell button, which brings up pop-up dialog.  Select divisions that will be using this field and select 'Save' button.
  * Start Date, End Date:  Select Start and End Date availability for this field for the particular tournament.  Clicking down-arrow brings up a pop-calendar widget.
  * Start Time, End Time: Select baseline start and end times for this field on each day that is available.  Clicking down-arrow brings up a time selector widget.
  * Days of Week: Clicking on cell button brings up pop-up dialog with days-of-week.  Check days of week that field is open for use.  Select 'Save' button to save.
  * Detailed Config: Use Detailed Config to specify irregular field availability schedule if it cannot be described the universal 'days of week' and start time/end time specifications.
    * Bring up Editable Calendar UI by selecting 'Config Exceptions'
    * Find Field Availability Schedule for particular date, if change is desired.  Use Days/4 days/Week/Month view as required.  Select Availability time span.  Using selection and button widgets to the left of the calendar, select 'Delete Event' to eliminate field availability for that entire day; or change date and/or time space through the date/time pop-up widgets.  Press 'Change Event' to see time/date change on the Calendar UI.  If acceptable, ensure selecting 'Save Change', or select 'Cancel Change' to cancel the proposed change'
    * Select 'Update Field Info' button above grid to save all configuration information to the backend server.
    
