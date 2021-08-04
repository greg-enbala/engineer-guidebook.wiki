<img width="600px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/assembly-line.jpg" />

# Agile process
The communication and process management tool we use is Jira and  can be found here: [https://enbala.atlassian.net](https://enbala.atlassian.net).

In order to effectively communicate with outside stakeholders and amongst ourselves about all the engineering work that makes up our product we have adopted an Agile inspired strategy. This consists of a few main pillars:

## Stories
Stories are the deliverable units of work. Stories are meant to be full end to end features or parts of features that can be tested by QA in the way that the user would interact with the feature.

## Grooming
During grooming we are presented with stories and we decide things like:
 * Is the story written in a way that we understand what is requested?
 * What is our complexity estimate for the story? (story points)
 * Are there any blockers for the story?
 * If our estimate is a 5 or larger should and can the story be broken up into smaller pieces?

## Story points
<img width="300px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/story-points.png" />

Story Points are our complexity estimate for stories. Our scale is 1, 2, 3, 5, 8, too big. There are no other estimate values. There are no hard and fast rules for what level of complexity is assigned to what number and what exactly the numbers represent is seen as being determined by the individual teams over time. 

We do, though, try to standardize on 5 being where we start considering if the story can be broken into smaller pieces, 8 points being where we strongly consider breaking the story into smaller pieces and we also consider 8 points to be at risk for not being complete-able in 1 sprint. Anything larger than 8 is too big and must be broken down.

## Planning
During planning we decide how much work we can work on for the next iteration. We use our story point estimates set in grooming and the number of story points completed in previous iterations to determine which stories to bring into the commitment for the next iteration.

## Commitment
The commitment is the collection of stories we _think_ we can get done in the iteration. These are the stories that we should focus on getting done each iteration and we should help get them completed, if we can, before picking up other work or working on tech debt.

## Iterations
We divide our time up into 2 week segments we call iterations. At the beginning of each iteration is a planning meeting and at the end of each iteration is a demo day.

## Daily Standups
On every day except for Monday and planning day, we have daily stand-ups to talk about work in progress, make team announcements, discuss potential blockers, and other such engineering / product oriented daily happenings.

# Using Jira

## Assigning work
Stories are brought to a team by the team's PO and brought into an iteration by agreement between everyone on a team. Individual stores are picked up by engineers at their discretion. Stores do not get assigned directly to an engineer by anyone other than the engineer themself.


## Jira Status

<img width="200px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/jira-status.png" />

The Jira Status should be used to indicate the current status of work being don on a story.
* `Todo` : The story is in the commitment but hasn't been started
* `In Progress` : An engineer has started work on the story
* `PR Review` : The story has a corresponding open PR that would complete it.
* `PR Complete` : The PR for the story has been merged into `main`
* `Test Review` : 
* `PO Review` : 
* `Done` : 

## Assignee
<img width="300px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/assignee.png" />

Remember to assign the story to yourself if you pick it up!
If you worked on it with other people you can add them to the `Additional Assignee` field if you want.

## Picking up extra work outside of the commitment
If the current iteration in Jira has all stories being assigned, and none of our team members need assistance with meeting their iteration commitments, then we may explore pulling in prioritized backlog work into the current iteration.  When this occurs, the team member will reach out to the product owner and notify them of the story they are targeting to pull into the iteration and make their intentions known.  We should only pull in work that we have an opportunity to complete meaning we should strive to choose a suitably sized work item for the time remaining in the current iteration.

## Marking Stories as blocked
<img width="500px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/blocked.png" />

If a story is blocked by another story, meaning that story A cannot be completed until story B is completed, you must make sure it is marked as such in Jira.

# Working hours

We are all expected to work an 8 hour day. What 8 hours you choose though is somewhat flexible. Because we are a remote-first team that is spread around the country, we are committing to keeping 5 core hours of 9AM PST to 5PM EST.

Here are the core hours for the 4 main US timezones:


| | PST| MST | CST | EST |
|--|--|--|--|--|
| Start | 9:00am | 10:00am | 11:00am | 12:00am |
| End   | 2:00pm |  3:00pm |  4:00pm |  5:00pm |


# Communication during Core Hours
As a team, we commit to making ourselves available to our fellow engineering team members during our core hours. This means that while we’re online in Slack, we’ll make an effort to answer inbound questions from our fellow teammates (via direct message or tagging in Slack) and expect similarly from them. We also understand that if someone is offline then they’re either unavailable or purposefully trying to focus on something.  If it is late at night, or during holiday or weekend hours we can expect that we will not be bombarded offline by well-meaning teammates.

If we’re online and have notifications turned off, or Do Not Disturb enabled, then our teammates can assume that this means their message will not be answered or even viewed right away.  If the need is timely and/or urgent it would be advised to seek other council during that time or sending an email so the matter may be followed up on when the individual is available.


# Scheduling meetings
For scheduled meetings and appointments, Outlook Calendar is used by the organization for scheduling time during the day.  This tool should be used when attempting to setup a formal discussion time and it is automatically maintained when planning out the day’s meeting attendance requests.  Meeting invitations should indicate whether someone is required or optional for the meeting and it is helpful for the meeting organizer for the person to accept, reject or mark tentative for their own planned attendance.   

# Communication during time Off
If someone receives a message or request on their planned time off, holiday then it is the common expectation that the person would not be available to respond to the message until they return to the office. As such please be sure to make liberal use of the calendars in Outlook and BambooHR if you need to confirm someone’s absence or inability to respond to your message.

# Assume best intentions in communication

As engineering team members with Enbala, we all understand that oftentimes the organization is working in a very siloed and pressure filled deadlines.  Because of this we understand that if there seems to be a miscommunication or message sent with a sideways attitude, that we don’t take this personally.  If anyone has constructive criticisms, we will expect to receive those in a direct manner and never in a passive aggressive tone.

How do we want to decide how to handle disagreements, tell someone to suggest a call.  No grenade throwers.  Seek assistance from 3rd party team members if we’re having trouble reaching an agreement – expectation is the responsibility to resolve the conflict is on the participants in that conflict.

Expectations are management will intervene to address patterns of conflict drivers. 

# Managing interruptions

Context switching can fragment the workday and leave us at the end of all the interruptions wondering where our entire workday went. Empirically, every interruption causes between a 30-45-minute interruption as someone is shocked out of their working flow, and then has to take the time digging back into sometimes complex challenges.

Making yourself available for interruptions is partly the responsibility of the individual. If you are busy feel free to mark yourself as unavailable or away in slack or even close slack if you need to concentrate. If you are marked as available it is safe for other team members to assume that that is the case.




# Pull Requests

## 2 approvals
Pull requests in the VPP repo require 2 approvals to be merged in. This is to help spread knowledge of changes around the organization and to hopefully have more thorough reviews by geting more eyes on each PR.

## Asking for reviews
It is ok to ask either specific people or generally to review a PR. You may contact individuals directly or ask for a review in any channel on slack.

## Scheduling a PR walk through
If a PR is particularly large, important, or interesting, or for any reason at all, you may schedule an open walkthrough or ask if anyone would like a walkthrough. This is often a great way to help people understand your changes, and encourage others to review it.

## WIP PRs
It is encouraged to open PRs early in your development of a story, but you must mark them as WIP if they are incomplete or they are complete and the tests are not yet passing.


# Sev 0 and Sev 1 stories and bugs
<img width="300px" src="https://raw.githubusercontent.com/greg-enbala/engineer-guidebook/main/images/severity.png" />

When stories or bugs are so urgent that they need to interrupt a sprint they will be tagged as either `Sev 0` or `Sev 1`. During a standup or even in a slack channel, a PO will announce that a `Sev 0` or `Sev 1` has been added to the iteration. When this happens there are rules around picking the story up.

* `Sev 0` : Immediate issue, engineer assignment to happen asap, must be started within 24 hours.
* `Sev 1` : Urgent issue, engineer assignment to happen soon, must be picked up within 48 hours

When this happens it is ok to stop work on another story and it is up to the team to determine what stories to stop work on.

