**Context**

I'm frequently looking up some text phrase (medical terminology) from a PDF, class ppt, or a webpage on Google.  This requires 6 steps: 1) highlight text, 2) Ctrl+C, 3) launch internet browser/click on already-opened internet browser, 4) click on address bar, 5) Ctrl+V, 6) press enter.

To lessen the number of steps, created an app that runs in the system tray:
![](https://github.com/kennyhleung/SearchHighlightedText/blob/master/Wiki/appRunningInSystemTray.jpg?raw=true)

The app monitors for keyboard shortcut **Ctrl+;** and **Ctrl+'** , which then copies whatever text is highlighted (to Windows' clipboard), launches a new browser tab, and googles it.
So now the steps are: 1) highlight text, 2) Ctrl+; to search as text or Ctrl+' to search for images.

Note: Ctrl+L is already built in to web browsers as keyboard shortcut to the address bar.

Also, 
* Ctrl+[ or Alt+UpArrow will insert an up arrow character (↑)
* Ctrl+] or Alt+RArrow = →
* Ctrl+\ or Alt+DownArrow = ↓
* Alt+A = α
* Alt+B = β
* Alt+D = δ
* Alt+G = γ

_Alt-combos is finicky. With the Alt button down, no characters can be typed.  Try letting go as soon as you press Alt+A, Alt+B, Alt+D, or Alt+G.  Also, if some app you are using has it mapped to something else, this won't work well at all._  

I've stopped using Alt-combos to insert symbols, and moved to using [this](https://github.com/kennyhleung/InsertSymbols/wiki/Numpad-to-Insert-Symbols) to insert symbols. But you need to have a numpad for that.


**Setup**
1) Download the exe from [https://github.com/kennyhleung/SearchHighlightedText/raw/master/bin/Release/SearchHighlightedText.exe](https://github.com/kennyhleung/SearchHighlightedText/raw/master/bin/Release/SearchHighlightedText.exe)

2) Move the file from your downloaded location to C:\Users\\{your username}\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup. 
(Quick way to get to that location:  Launch Run window (Windows+R), type _shell:startup_, and press OK.)
_This is so that each time you (re)start your computer, this will be running already._

3) Double-click on the exe to run it (this time).

**Additional Notes**

Opens a new tab each time.  That's okay for me.  When there's too many tabs, I just right-click on a tab and press "Close other tabs" / "Close tabs to the right".