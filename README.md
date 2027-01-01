------------------
 ACCF TOOLS
------------------

   JINGLE MODE   -   Find the acre Jingle will be in from a map screenshot & axe info
   ACRE VIEWER   -   Look at every acre and square for hybrid flowers. Has a golden watering can mode
   FLOWER MANAGER  -  Note which flowers are occupying acres

------------------------------------------------------------------------------
 START
------------------------------------------------------------------------------
   1. Extract the whole zip, then double-click "ACCF Tools.exe".

   2. Python 3.10 or newer must be installed (python.org). The first run
      installs numpy and pillow for you (internet needed, about a minute).

   3. Have TownCapture automatically saving images and have the directory set to: ACCF Tools/screenshot_here
       Make sure that it gives a clean enough screenshot

   The Settings button (top left) has the picture folder, "Find in folder now",
   and the hotkeys.
   "Keep map screenshots" will save your map screenshots
   "Find Automatically" will automatically scan the map upon taking a picture


------------------------------------------------------------------------------
 JINGLE MODE
------------------------------------------------------------------------------
   Shows the acre Jingle will be in. The acre with the red dot has always
  been the correct acre from my testing. I am not sure if he can spawn in
  the lower confidence acres, but he is guaranteed to spawn in that row for sure

   Grabs the total trees in the town and runs a calculation to estimate what the odds
   are that you can chop the entire town down with that amount of axes.
   The base axe odds are (total trees - 4) to account for the villager houses spawning.
   The odds in parenthesis are derived from (total trees - 14). The extra -10 comes from
   the spare ~10 trees you leave while catching tree bugs.


------------------------------------------------------------------------------
 ACRE VIEWER
------------------------------------------------------------------------------
   Click an acre (or use the arrow keys) to see the acre color coded as 16x16. 
  Hover a square to see what type of tile it is. You can deselect by clicking again.

   Highlight list:
   Click to isolate specific tiles.

   Eggs:
   Click "Real egg" and/or "Fake egg" under Other to put them on the map.
   Real eggs are guaranteed to be tokens, and white eggs will be candy.
   There is not a 100% consistent way to get the exact position of an egg.
   However, if an acre only has a real egg with no fake egg, then any dig spot
   in that acre which is NOT a fossil or pitfall will be a real egg.
   If you see a real egg in its exact predicted spot, then it will be correct.
   Otherwise, it will always be in that acre. Be weary of fake eggs being in the same acre.

   Golden can mode (button in the top right, greyed out outside the Acre Viewer):
   Every acre shows Trees, Flowers and Score: Great = 101+ (green with a star),
   Good = 95-100 (blue), Fair = < 95 (red).

   Click an acre to change the tree and or flower count with - and +.
   You can press tab to switch between the two.

   Hotkeys (change them in Settings):

      +  -       add or take 1 from trees or flowers

      Tab        switch between trees and flowers (the arrows show which one)

      Del        remove your changes to the selected acre

      Arrows     move between acres, wrapping round at the edges

      T  F       colour a tree or flower on the square under the mouse
                 (works with golden can off too)

      1 to 7     set the acre to 101, 100, 99, 98, 97, 96 or 95


   "Reset all acres" (at the bottom) removes every change.


   Colour squares and notes:
   Click the Tree or Flower square to pick its colour. A coloured square is a
   "plan". The numbers in brackets show the trees, flowers and score the acre
   would have with them. Press the same key on it again to take it off.
   Notes are kept per acre.

   Chance of 14 day skip:
   The chance of being able to get the perfect town status, then skipping 14 days in one travel.
   The town is assumed to be free of items, trash, rafflesia and weeds.
   It also has odds for if its raining (flowers lower chance of wilt, breeding is not accounted for),
   and it has odds for if it is winter (Dandelions do not grow)
   It also accounts for villagers moving in.


------------------------------------------------------------------------------
 FLOWER MANAGER
------------------------------------------------------------------------------
   Click an acre (Ctrl-click to pick several), then click a flower.
   Mostly useful as a rememberance guide for All Hybrid Flowers


------------------------------------------------------------------------------
 USEFUL NOTES
------------------------------------------------------------------------------
Data files include all the supported seeds in the program, which are:
```
December 24th 2020 > 8:00pm - 8:30pm

December 17th 2020 > 8:20pm - 8:50pm

December 24th 2000 > 8:00pm - 8:30pm

August 30th 2024 > 5:00pm - 5:20pm

April 17th 2022 > 2:00pm - 2:20pm
```
(let me know if you want a time frame added)

The red circle is only a prediction, it will not always be accurate.
The acre that his prediction is in will be correct 95% of the time.
--------------------------------

------------------------------
FINAL

This program does not have a built in screenshot function.
You will need to use "AC Capture Tool" or TownCapture.

https://github.com/hey-Ed/AC-Capture-Tool/releases - AC Capture Tool by Ed (better for the most consistent screenshots)
https://www.speedrun.com/accf/resources/sdpj5 - TownCapture by esmie



-------------------
DOWNLOAD
-------------------
[Latest Release](https://github.com/sptaln/ACCF-Tools/releases/latest)
If jingle is not in the predicted acre, he should always be on the same row.

Tell me if you find any bugs or get an unseeded map inside of the correct timezone Ty
-----------------
