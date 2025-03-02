So you are here for modding this "game..." well here are the functions implemented for modding/debugging

render_text()

log()

# render_text()

render_text is to well... render text!

This is the syntax:
### render_text(screen, GAME_FONT, x, y, text, r, g, b)

The screen and GAME_FONT must NOT Be changed, they must be kept like that

**x and y**: where the text is gonna get drawed

**text**: the text/variable to draw to the screen

**r, g, b** : the RGB Color values of the text

Examples:

render_text(screen, GAME_FONT, 12, 42, "Hi", 255, 255, 255)

render_text(screen, GAME_FONT, 66, 872, "Balls", 0, 0, 0)

# log()

Log is to write debug stuff to the console whenever you put it in the script

Syntax:
### log(text, skipDebugCheck, isDebugEnabled, isWarning)

**text**: the text that it's gonna get written to the console

**skipDebugCheck**: it's a boolean, it's used to tell the script whenever to skip the debug check

**isDebugEnabled**: just write debug

**isWarning**: tell it that it's a warning

Examples

log("I am dying, please help", True, debug, False)

log("Holy shit", False, debug, True)

