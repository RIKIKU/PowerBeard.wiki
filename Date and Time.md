At this point in time, all Functions in this module output dates as a string and not a DateTime object, unless otherwise specified in the help.

The main reason for this is that TVDB doesn't seem to follow any standard where timezones are concerned so I figured that it might as well be represented as a string.  This is of course is up for debate and I look forward to hearing anyone's opinion.