# Student Set
A grouping of hunts with a common database of student data. Participant information like student identifier (or number), homeroom and grade are constant no matter what [hunt](https://github.com/KyleRAnderson/Reindeer-Hunt-Online/wiki/Definitions#reindeer-hunt-hunt) they are in, but information like their hunt status is unique to the hunt. Therefore, it makes sense to have a common database for student data for students that are participating in multiple hunts.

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