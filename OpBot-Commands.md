All commands must start with a mention to OpBot (e.g. @OpBot or whatever your OpBot is called on your server).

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
TY | Tyth (new 5.2 operation)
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
@OpBot c tue 16 kp  
@OpBot cre KP 8 Fri  
@OpBot create rav 16 Thu 16:00 VM

## Signup yourself
@OpBot \<primary role>

\<primary role> is one of  
* tank  
* dps  
* heal (or heals, healz)


#### Examples
@OpBot dps  
@OpBot tank 

## Sign someone else up
@OpBot @\<user to signup> \<primary role>

#### Example
@OpBot @Aspallar heal

## Remove a signup (for yourself)
@OpBot remove

## Remove a signup (for someone else)
@OpBot remove @\<user to remove>

#### Example

@OpBot @Aspallar remove

## Changing a role

To change your role just signup again with the new role.

## Specify alternate roles (for yourself)

@OpBot alt [\<role>][\<role>][\<role>]

Specifying alt on its own with no roles will remove your alternate roles.

#### Examples

@OpBot alt dps  
@OpBot alt *  
@OpBot alt dps tank

## Specify alternate roles (for someone else)

@OpBot @\<user> [\<role>][\<role>][\<role>]

#### Example

@OpBot @Aspallar tank

## Signup as a reserve

Use the ALT command above, just don't signup as well.

## Add a note
@OpBot addnote \<The text of the note>

## Delete a note
@OpBot delnote \<notenumber>

where \<notenumber> is the number of the note, 1 for the first note 2 for the second etc,
or specify * to delete all notes.

## Display Group Finder Operations
@OpBot gf [\<days>]

where \<days> is the number of days to display, defaults to 7.

To avoid clutter the GF reply will be deleted after one minute.

## Edit current operation details

@OpBot edit \<op>\|\<day>\|\<size>\|\<time>|\<mode>

#### Examples

@OpBot edit 20:00  
@OpBot edit sv  
@OpBot edit sm  
@Opbot edit tue

## Raid Times

@Opbot raidtimes

This will show the time of the current operation in a large number of timezones.
As the resulting message is quite large it will automatically be deleted after three minutes
in order to avoid clutering the raid channel.

## Repost the current operation

@OpBot repost

This will repost the current operation, deleting the old operation message.

## Cancel the current operation

@OpBot no operation

## Purge messges

@OpBot purge

This will delete the last 50 or so messages in the events channel, with the exception of the current operation message. Can only be used by OpBot admin users. To avoid discord rate limits messages are deleted at a rate of one per 1.5 seconds. Use with caution.

## Version

@OpBot ver

This will display the version of OpBot that is running. Alternatively if you like
typing you can use '@OpBot version'.

