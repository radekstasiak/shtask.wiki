### Usage

The point is that every triggered slash commands pauses previous action and starts tracking time for a next (current) -  excluding first command of a day, as previous doesn' t exist yet
* (8:00 AM) ```/timetracker morning```
 app assumes you just started your day, registers timestamp, issues “Morning” message to announce channel and starts tracking your time as private 
* (8:05 AM) ```/timetracker inbox```
app registers a timestamp, stops counting time as “private” and starts tracking it as support (inbox can be defined as an action belonging to “support” group)
* (8:25 AM) ```/timetracker JIRA-1234```
app registers a timestamp, stops counting time as “support” and starts tracking time for JIRA-1234
* (9:30 AM) ```/timetracker standup```
app registers a timestamp, stops counting time for JIRA-1234, and starts tracking new task which is meeting
* (9:40 AM) ```/timetracker JIRA-1234```
app registers a timestamp, stops counting time for a meeting, and continues tracking time for JIRA-1234
* (11:40 AM) ```/timetracker JIRA-5678```
app registers a timestamp, stops counting time for a JIRA-1234 and tracks time for JIRA-5678 </br>
Then we have a lunches, other tasks, bla bla, till day is over
* (16:05 AM) ```/timetracker off```
app registers a timestamp, stops counting time for whatever your previous activity was, posts “Off” to announce channel and comes back with a day summary (displayed on a channel where you triggered the command i.e. slackbot):

### In result user receives a report like:
	Today you spent
	20 mins (0.2 points) on support tasks
	15 mins (0.05 points) on meetings
	175 mins (1.8 points) on assigned tasks
	35 mins (0.3 points) on private