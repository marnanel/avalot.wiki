**Also** is the [[Avalot]] subsystem for storing ancillary information about each room. The file [ALSO.PAS](https://github.com/tthurman/avalot/blob/master/avalot/also.pas) is a standalone editor which can edit Also files. This may provide insight into their format and use.

Also files contain:
* Up to 30 local objects, numbered 1 to 30. Each object has one or more names AND a description. For example, a tree might have the names TREE and OAK, and the description *A tall oak tree*; then typing "EXAMINE OAK" or "EXAMINE TREE" would show the description. Objects created in this way cannot be referred to when the player is not in that room.
* Another local object, object 0, has no name but its description is shown when the user types "LOOK".
* (Lino)
* *Magics* are a mapping between the numbers 1 to 15 and [[some opcode|Magic opcodes]].
* *Portals* are a mapping between the numbers 9 to 15 (note, not 1 to 15) and [[some opcode|Magic opcodes]].
* *Flags*: Every room has 26 boolean flags, lettered A to Z. The only ones which are significant in Avalot are:
 * P: the room is considered to be outside
 * B: you can hear the bells ringing from this room, if the bells are ringing
 * S: you do *not* get a point for entering this room for the first time.

(I'm still at work on this page)