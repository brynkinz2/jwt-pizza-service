# Incident: YYYY-MM-DD HH-mm-ss

## Summary

Between the hours of 12pm and 1pm, 3 users encountered a failure to order pizza. The event was triggered by an issue within the Pizza Factory, which is called when a user orders pizza. The event was detected by an alert from Grafana, and debugged by viewing the logs.

## Detection

This incident was detected when my traffic simulator was started. I had accidentally forgot I shouldn't close my laptop while it was running, so while I thought I could count on the alerts to let me know when the chaos ensued, I didn't get any alerts because there were no failures coming through. Once I got it back up and running, I got an alert showing that there were multiple failures to order pizza. 

I viewed the logs and saw the errors, but before looking too far into them, I decided to try it myself to make sure the failures weren't coming from the traffic simulator. Upon getting a failure, I checked the http response and saw a linkToFollow attribute. After simply searching the url, the chaos was stopped, and users were then able to order successfully.

Our team will be meeting with the Pizza Factory developers to discuss this issue and find how we can prevent it from happening again.

## Impact

Because of my mistake with the traffic simulator, the issue did not affect any more than 3 requests. However, because of this issue, we have taken action to create more security and stability in the Pizza Factory department.

## Timeline

All times are UTC.

- _0:35_ - Traffic simulator sleeps when the laptop does
- _7:21_ - Computer wakes momentarily and we see a surge in requests
- _7:22_ - Traffic goes back to sleep
- _12:45_ - Brynlee opens laptop and traffic resumes
- _12:47_ - Grafana alert to Brynlee's email notifying that there have been pizza failures
- _12:49_ - Brynlee finds errors hitting /api/order and tries to order herself.
- _13:05_ - Brynlee finds linkToFollow and follows it, chaos stops
- _13:10_ - After ensuring ordering works, we contact the Pizza Factory team and discuss options

## Response

I (Brynlee) responded to the incident immediately after receiving the email. After finding the linkToFollow as mentioned earlier and simply searching the url, the chaos was stopped, and users were then able to order successfully. The only delay between receiving the alert and finding the link was my roommate coming home and stopping me to talk for a few minutes.

## Root cause

The root cause was an issue in an API that we depend on, Pizza Factory. We will continue to work with them to prevent this in the future. 


## Action items

1. Meet again with Pizza Factory team to see how we can help.
2. If this issue happens again, see if there is a different team we can point our dependency to.
3. Ensure alerts are set based on our average user traffic. 

