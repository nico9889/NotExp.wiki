# The issue
There are two reasons why you may be here:
* you didn't resist to click that (!) near the "Export texts" option;
* you found this page by mistake, while searching the reason why the exported texts are completely messed up.

## Short version
Here's the reason in short: browsers doesn't expose enough information on the rendered text, in particular the used font (which doesn't always  match the selected one in OneNote).

## Long version:
There are multiple information that the add-on requires, but the browsers are not exposing.

The first information, is when the browser is wrapping the text, because the text doesn't fit the external box.

Before version 1.9.0 I was using a workaround: I was using a "monospace" font, which is a font that has every characters with the same width, making it easy to calculate the final length of a period.
Having both the period length and the text box size, I could split the text emulating the browser behavior.
But this wasn't accurate enough: https://github.com/nico9889/OneNote2XournalppAddon/issues/20.


Since version 1.9.0, I'm using a more advanced technique that permits me to know the "height" of every single characters in a page. 

This simplifies the previous check: if two characters in the same period are at different height, the text wrapped. And this is extremely accurate as well!

Every sounds good right now, right? In reality, there's another problem: now the text is placed matching the original one perfectly, but if the font isn't the same, it won't fit correctly in the exported document.

The solution would be to just match the font between OneNote and Xournal++. Which is very easy to say but... OneNote Web is using font that some operating system won't support by default (like Calibri on Linux). To make the things worse, browsers are using fallback fonts, but they don't expose to the add-on which font they are using.

Starting from version 1.9.2 the add-on is exporting the XOPP file using the same font declared by OneNote. This means that the text export is "broken" if the operating system doesn't support the font.

# The solution(?)
If you really need to use a specific font, you can install it manually on your operating system. It's out of the purpose of this page to explain how since there are too many operating systems and too many browsers.

If you don't, then you can change the font type before exporting the note. I know this is a very tedious work and I probably will add something in the add-on to help you with in the future.