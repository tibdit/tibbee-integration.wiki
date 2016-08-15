There are two main methods for handling callbacks when the tib initiator (in the main window) opens tib.me in a new browser window (the tibit window).

1. Using a pre-existing page
 * The CBK parameter is set to the root page at the same origin as the main window.
 * Initiating the tib causes the main window to open the tibit window
 * The main window polls the tibit window several times per second.
 * When the tibit window is redirected to the callback address, the opener window 
  * extracts the tib token, 
  * closes the tibit window,
  * performs any other tasks like updating main window content, setting localStorage, granting access.

2. Using a custom callback page
 * The CBK parameter is set to a page created to handle tib callbacks
 * The main window listens for events (eg localStorage)
 * Initiating the tib causes the main window to open the tibit window
 * When the tibit window is redirected to the callback address, the code at the callback address
  * extracts the tib token, 
  * closes the current window,
  * records the tib in a manner to trigger the main window to update
