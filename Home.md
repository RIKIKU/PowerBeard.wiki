# PowerBeard

## What's the point of PowerBeard and why did you write it?

###Short
PowerBeard was written to give users the ability to extend the functionality of SickBeard using PowerShell. It was written to make it easier for dummies like me, make cool things for SickBeard.  
###Long
SickBeard is pretty great, but there are some limitations to its functionality and unless you know how to write code in Python you are stuck with those limitations.

Powershell is growing in popularity and is being used by more and more people who have little to no experience in programming and may have never been classically trained in using computer programming languages. I am one of those people and I wanted a way to interact with SickBeard in PowerShell and since there wasn't a module already, I decided to make one. I figured that once I had a way of combining the power of SickBeard and PowerShell, I could do almost anything and hopefully you can too!

## Commandline use.
To use any of the Functions that are in the PowerBeard module, you need to first create a server connection string. You can do this in a number of ways but the easiest is to use the New-SickBeardConneciton function. You can pipe the output of New-SickBeardConnection straight into any of the functions, or you could store the output in a variable for reuse throughout a script.

## Advanced API calls.
Every single function (except New-PowerBeardConnection) will make an API call to the SickBeard service every time it is used. This might not be the most efficient method of using the API for your script and you might be better served making a chained API call to get what you want from the server. To do this, you can use New-PowerBeardCommand. You should also take a look at the [SickBeard API Documentation](http://sickbeard.com/api/#apiadvanced) as it will explain the principals of making a chained API call.

##Date and Time.
At this point, all Functions in this module output dates as a string and not a DateTime object, unless otherwise specified in the command help.

The main reason for this is that TVDB doesn't seem to follow any standard where time zones are concerned so I figured that it might as well be represented as a string.  This is of course is up for debate and I look forward to hearing anyone's opinion on the matter.
 