The **scrolldrivers** are a subsystem which deals mainly with the display of dialogue boxes. A **scroll** is [[Avvy]] jargon for a dialogue box, because in [[Avaricius]] they looked like paper scrolls; in Avalot, they may also take other forms, such as speech bubbles. Although there is in fact only one such subsystem in any game, the name "scrolldrivers" is always plural. For Avalot, they live in the file [scrolls.pas](https://github.com/tthurman/avalot/blob/master/avalot/scrolls.pas).

The principle method of communication with the scrolldrivers is through a character stream. All printable characters sent to this stream will appear in a dialogue box. Control characters have various special functions, as listed below.

The scrolldrivers were inspired by, and partly named after, the similar system of [VDU drivers](http://central.kaserver5.org/Kasoft/Typeset/BBC/Ch34.html) on the BBC Micro.

## Control characters

(I'll add a list here later)