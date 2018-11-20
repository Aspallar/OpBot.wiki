All commands must start either with a mention to OpBot (e.g. @OpBot or whatever your OpBot is called on your server), or an exclamation mark (!).

Parameters enclosed in square brackets [] are optional.

See the [Home Page](https://github.com/Aspallar/OpBot/wiki) for a screenshot of the commands in action.

## Create a new operation event
@OpBot create [\<op>] [\<size>] [\<day>] [\<time>] [\<mode>]

The create command can be abbreviated to c.  
The parameters can appear in any order and any of them can be omitted.

\<op> is one of  

\<op> | Operation
--- | ---
EV | Eternity Vault  
KP | Karagga's Palace  
EC | Explosive Conflict  
TFB | Terror From Beyond  
SV | Scum and Villainy  
DF | The Dread Fortress  
DP | The Dread Palace  
RAV | The Ravagers  
TOS | Temple of Sacrifice  
GF | Group Finder *(will create whatever op is in group finder on the specified day.)*
TC | Toborro's Courtyard
EYE | The Eyeless
MG | Valley of the Machine Gods
XEN | Xenoanalyst II
CM | Colossal Monolith
WB | World Boss *(Use notes to specify which ones)*
OTH | Other *(Use notes to specify details)*

\<size> is 8 or 16

\<day> is the day of the operation (mon, tue, wed etc)

\<time> is the time of operation in UTC.

\<mode> is one of 
* SM  
* VM  
* MM  

If a parameter is omitted the defaults are  

| Param | Default |
--- | ---
\<op> | GF
\<size> | 8
\<day> | today
\<time> | 19:30 UTC (18:30 UTC during summer time)
\<mode> | SM

#### Examples:
@ObBot c tue  
!c tue 16 kp  
!cre KP 8 Fri  
@OpBot create rav 16 Thu 16:00 VM

## Specifying which operation

All the following commands that affect an operation take an optional -OPn where n is the operation number you wish the command to operate upon. The operation number is the big blue number at the top left of the operation message.

You can omit the OP part of -OPn, e.g just -n where n is the operation number.

You can also set a default operation for yourself using the setop command (see below), if no -OPn switch is specified in the command the the command will operate on your default operation, or the lowest numbered operation if you have not used the setop command.

## Signup yourself
@OpBot \<primary role> [-OPn]

\<primary role> is one of  
* tank  
* dps  
* heal (or heals, healz)

#### Examples
@OpBot dps  
!tank -op3

## Sign someone else up
@OpBot @\<user to signup> \<primary role> [-OPn]

#### Example
@OpBot @Aspallar heal  
! @Aspallar heal -op2  
! @Aspallar heal -2

## Remove a signup (for yourself)
@OpBot remove  
@OpBot remove -op3 

## Remove a signup (for someone else)
@OpBot remove @\<user to remove> [-OPn]

#### Example

@OpBot @Aspallar remove  
@OpBot @Aspallar -op3 remove  

## Changing a role

To change your role just sign up again with the new role.

## Specify alternate roles (for yourself)

@OpBot alt [\<role>][\<role>][\<role>][-OPn]

Specifying alt on its own with no roles will remove your alternate roles.
Specify 'all' or * as a role for all roles.

#### Examples

@OpBot alt dps  
@OpBot alt * -op2  
@OpBot alt dps tank  

## Specify alternate roles (for someone else)

@OpBot @\<user> alt [\<role>][\<role>][\<role>][-OPn]

#### Example

@OpBot @Aspallar tank

## Signup as a reserve

Use the ALT command above, just don't signup as well.

## Add a note
@OpBot addnote \<The text of the note> [-OPn]

## Delete a note
@OpBot delnote \<notenumber> [-OPn]

where \<notenumber> is the number of the note, 1 for the first note 2 for the second etc,
or specify * to delete all notes.

## Display Group Finder Operations
@OpBot gf [\<days>]

where \<days> is the number of days to display, defaults to 7.

To avoid clutter the GF reply will be deleted after one minute.

## Edit current operation details

@OpBot edit [\<op>] [\<size>] [\<day>] [\<time>] [\<mode>] [-OPn]

#### Examples

!edit 20:00 sv -op2  
!edit sv -op2  
@OpBot edit sm  
@Opbot edit tue  

## Set your default operation

@OpBot setop \<operation number>  
or  
@OpBot op \<operation number>  

This will make all subsequent commands executed by you work on the operation specified
when the command does not contain a -OPn switch.

#### Example

@OpBot op 2

## Raid Times

@Opbot raidtimes [-OPn]

This will show the time of the selected operation in a large number of timezones.
As the resulting message is quite large it will automatically be deleted after three minutes
in order to avoid clutering the raid channel.

## Repost the current operation

@OpBot repost

This will repost the current operations, deleting the old operation messages.

## Close an operation

@OpBot close \<operation number>

Note that operations are automatically closed shortly after their start time has been reached.

#### Example

@OpBot close 2

## List all open operations

@OpBot list

## Personal alerts

If you want you can request the OpBot to PM you whan a new event is created by using the command

!alertme

To turn alerts off just repeat the command, it toggles alerts on anf off. Please make sure that your discord settings allow personal messages from
the OpBot account before using this command.

## Monitor Twitter

OpBot can monitor twitter during server downtime looking for the "servers are available again" tweet. As soon as it is detected a message is posted alerting users that the servers are back online and OpBot stops monitoring twitter. The command is

!monitor

Note that you should only start the monitoring when the servers are down, if you use the monitor command while they are up OpBot will post the message immediately.

You can stop monitoring twitter before the servers are back online by using the command

!monitor stop

## Purge messges

@OpBot purge

This will delete the last 50 or so messages in the events channel, with the exception of the current operation messages. Can only be used by OpBot admin users. To avoid discord rate limits messages are deleted at a rate of one per 1.5 seconds. Use with caution.

## Version

!ver

This will display the version of OpBot that is running. Alternatively if you like
typing you can use '@OpBot version'.

