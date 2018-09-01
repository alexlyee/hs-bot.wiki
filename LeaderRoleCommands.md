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

The purpose of subjects is to bring all classes together from one subject to one place and to enable visitors to use the subject role to join the conversation.

### Class Subject.Add [name]

### Class Subject.Remove [name]

### Class Subject.Display

