# Announcements Module
[announcements.lua](https://github.com/IBlackI/factoriommoscenarios/blob/master/announcements.lua)

## Function
This module has two lists: one with periodic announcements and one with welcome messages. 
The welcome messages get sent to the user as soon as they join, the periodic announcements keep getting announced every x seconds

## Configuration
Near the top of the file there will be this function:  
```
Event.register(-1, function()  
	global.announcements = {}  
	global.announcements.announcement_delay = 600  
	global.announcements.announcements = {  
		"Someone was really lazy and forgot to change this. Shame on them."  
	}  
	global.announcements.intros = {  
		"Someone was really lazy and forgot to change this. Shame on them."  
	}  
end)
```  
 There are 3 settings in there:  
Announcements_delay is the delay in seconds between announcements  
announcements is a list of all the announcements to loop through  
intros are the messages which are displayed when someone joins.  
