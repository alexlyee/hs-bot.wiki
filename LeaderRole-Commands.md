**Requires ChannelManagerRole, DirectorRole, GroupManagerRole, or VoiceManagerRole**

# Group [GroupType]
_Generates groups attached to the `School`._
_Below are the different GroupTypes and their corresponding syntax._

## Class [name] [teacher] [hours] [subject]
_If the given name, teacher, hours, or subject include spaces wrap them in quotations._
_Hours is a comma-separated list._

**With a subject**
This command will create a role for each hour named by the: "hour, teacher, subject". This role will be attached to the existing subject channels.

**Without a subject**
This command will create a role for each hour named by the: "hour, teacher, subject". This role will be attached to a new channel named by the role.

Note: This does not create hours, teachers, or subjects of the school. They must be added manually.
Note: The teacher, hour (or hours), and possibly subject **must** match with a corresponding teacher, hour, and subject in the school.

The purpose of subjects is to bring all classes together from one subject to one place and to enable visitors to use the subject role to join the conversation.

### Class Subject.Add [name]
_Adds a subject to the school with name [name]._

Contains a reference ID, name, voice channel, text channel, and role.

### Class Subject.Remove [name]
_Removes a subject with name [name]._

### Class Subject.Display
_Returns each subject in school with their corresponding information._

### Class Teacher.Add [name]
_Adds a teacher to the school with name [name]._

Contains a reference ID, and name.

### Class Teacher.Remove [name]
_Removes a teacher with name [name]._

### Class Teacher.Display
_Returns each teacher in the school with their corresponding information._

### Class Hour.Add [title]
_Adds an hour to the school with title [title]._

Contains a reference ID, and title.

### Class Hour.Remove [title]
_Removes a hour with title [title]._

### Class Hour.Display
_Returns each hour in the school with their corresponding information._
