**Context**

I'm frequently looking up some text phrase (medical terminology) from a PDF, class ppt, or a webpage on Google.  This requires 6 steps: 1) highlight text, 2) Ctrl+C, 3) launch internet browser/click on already-opened internet browser, 4) click on address bar, 5) Ctrl+V, 6) press enter.

To lessen the number of steps, created an app that runs in the system tray:
![](https://github.com/kennyhleung/SearchHighlightedText/blob/master/Wiki/appRunningInSystemTray.jpg?raw=true)

The app monitors for keyboard shortcut **Alt+C**, which then copies whatever text is highlighted (to Windows' clipboard), launches a new browser tab, and googles it.
So now the steps are: 1) highlight text, 2) Alt+C.

**Setup**
1) Download the exe from [https://github.com/kennyhleung/SearchHighlightedText/raw/master/bin/Release/SearchHighlightedText.exe](https://github.com/kennyhleung/SearchHighlightedText/raw/master/bin/Release/SearchHighlightedText.exe)

2) Move the file from your downloaded location to C:\Users\\{your username}\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup. 
(Quick way to get to that location:  Launch Run window (Windows+R), type _shell:startup_, and press OK.)
_This is so that each time you login to your computer, this will be running already._

3) Double-click on the exe to run it (this time).

**Additional Notes**

Opens a new tab each time.  That's okay for me.  When there's too many tabs, I just right-click on a tab and press "Close other tabs" / "Close tabs to the right".

I use Chrome as my internet browser.  Alt+D is the keyboard shortcut that moves focus to the address bar (for quick search on existing tab), so Alt+C seemed to make the most sense (; relates to Ctrl+C as well as Alt+C will also copy whatever text is highlighted to clipboard).

**Troubleshoot**
* Some documents or webpages prevent you from copying.  i.e. if you cannot Ctrl+C/Ctrl+V some text from a PDF doc or webpage, then Alt+C won't work as well.
* Clipboard sometimes is locked up by a program running on your computer.  Close programs that may be locking the clipboard until Ctrl+C/Ctrl+V works.