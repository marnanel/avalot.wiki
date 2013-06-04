The **scrolldrivers** are a subsystem which deals mainly with the display of dialogue boxes. A **scroll** is [[Avvy]] jargon for a dialogue box, because in [[Avaricius]] they looked like paper scrolls; in Avalot, they may also take other forms, such as speech bubbles. Although there is in fact only one such subsystem in any game, the name "scrolldrivers" is always plural. For Avalot, they live in the file [scrolls.pas](https://github.com/tthurman/avalot/blob/master/avalot/scrolls.pas).

The principal method of communication with the scrolldrivers is through a character stream. All printable characters sent to this stream will appear in a dialogue box. Control characters have various special functions, as listed below. There is a single-byte register, which may be changed using **^S**, and a buffer of text which the scrolldrivers have received but not yet displayed. The scrolldrivers in Avalot (but not Avaricius) perform wordwrapping automatically.

The scrolldrivers were inspired by, and partly named after, the similar system of [VDU drivers](http://central.kaserver5.org/Kasoft/Typeset/BBC/Ch34.html) on the BBC Micro.

## Control characters

**^B** displays the current contents of the buffer as a speech bubble, then clears the buffer. The colour and position of the bubble are determined from the register. If the register is zero, the bubble will be grey and centred; this also happens if there is some other error, such as attaching a bubble to a sprite which is not on the screen. If the register is between 1 and 9, the bubble will be attached to the sprite with that number, and the colours will be taken from the sprite's definition. If it is 10 or above, the position (and colour?) will be taken from a [[ped|Peds]].

**^C** causes text to be centred.

**^D** - In general, a ^P is automatically appended to any string sent to the scrolldrivers, causing the text to appear onscreen immediately. However, ^P is not appended if the string ends with ^P, ^Q, ^B, or ^D. Of these, ^P, ^Q, and ^B show the buffer text immediately anyway. ^D, however, is otherwise a no-op. Thus ending the string with ^D allows text to lie in the buffer and be added to later.

**^G** rings the system bell.

**^I** inserts spaces until the next tab stop.

**^L** causes text to be left-justified. That is, it undoes the effect of ^C.

**^M** (when displayed) moves to the beginning of the next line.

**^P** ("paragraph") displays an ordinary dialogue box. This is not usually needed explicitly, because the scrolldrivers add it in automatically at the end of most strings they receive. See ^D.

**^Q** puts up a dialogue asking a yes/no question.

**^S** sets the scrolldrivers' register. The following character is swallowed; if it is between '0' and '9' inclusive then the register is set to the value of that character (e.g. '0' sets the register to 0), and if it is between 'A' and 'Z' then the register is set to corresponding values from 10 to 36. This is case-sensitive. The behaviour of other values is undefined.

**^V** selects an "icon" for the next dialogue box based on the value of the register. Icons are often symbols such as a circled question mark or an exclamation mark in a triangle, but some special dialogue boxes (such as "about" and "game over") are also accessed in this way.