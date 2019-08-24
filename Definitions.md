# Participant Set
Also called: **Roster**

A grouping of hunts with a common database of participants. Participant information like the identifier and name are constant no matter what [hunt](https://github.com/KyleRAnderson/Reindeer-Hunt-Online/wiki/Definitions#reindeer-hunt-hunt) they are in, but information like their hunt status is unique to the hunt. Therefore, it makes sense to have a common database for participant data for students that are participating in multiple hunts.

# Reindeer Hunt, "hunt"
The actual hunt containing matches and linked to student data for the students participating in the hunt. Hunts have multiple rounds.

# User Roles
All users are able to create their own [hunt](https://github.com/KyleRAnderson/Reindeer-Hunt-Online/wiki/Definitions#reindeer-hunt-hunt). Each individual hunt will have a set of users with certain permissions and roles. A user who has a role in one hunt within a [student set](#student-set) will not necessarily have the same permissions in all other hunts in that student set. The current roles are:

| Role Name| Manage (add/edit) users in the hunt | View Student Data | View Match Data | Edit Match Data | Edit Student Data | Note |
| --- | --- | --- | --- | --- | --- | --- |
| Owner | ✅ | ✅ | ✅ | ✅ | ✅ | There is only one owner per hunt. By default, it is the creator. |
| Administrator | Cannot modify the owner's permissions. | ✅ | ✅ | ✅ | ✅ | |
| Manager | ❌ | ✅ | ✅ | ✅ | ✅ | |
| Helper | ❌ | Only view non-sensitive data | Only view non-sensitive data | Can only submit winners. | ❌ | |
| Viewer | ❌ | ❌ | Only non-sensitive data | ❌ | ❌| |


# Matchmaking types
## Between participants of equal value attributes
In this type of matchmaking, participants with identical attributes are isolated into their own group for matchmaking and then placed against one another.

**Example**: Given a participant with the attribute `grade`, which is an integer. There are participants with grades varying from 9-12. Participants will be split into groups, one for 9, one for 10, one for 11 and one for 12. They will then be matched with one another *within* those groups such that no participant with one grade will be placed against another participant of a different grade.

## Between participants of unequal value attributes
In this type of matchmaking, participants with a selected identical attribute are placed against participants with a different value for that attribute and not with participants with an equal value for that attribute.

**Example**: Given a participant with the attribute `homeroom`, which is an integer. Participants each have one of the following values for homeroom: 901-912, 1001-1010, 1101-1109 and 1201-1216. 
Participants from one homeroom (say 901) will be placed against participants from any other homeroom number (like 902, 1001, 1212).