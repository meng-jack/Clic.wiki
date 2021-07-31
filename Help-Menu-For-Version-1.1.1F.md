# Help Menu
**For Version:** `1.1.1F` (1.1v is a stub and is a bugged version)

**Java Versions:** 16SE
___

**Notice** All following information and pictures are in their vanilla/unmodified state!

**Places you can follow up:**

Discord Server | [Click here](https://discord.gg/PbJQRT9zQ8)

My Email | [Click Here](https://raw.githubusercontent.com/exoad/exoad/extra/ex.txt)

Download this version | [Click Here](https://github.com/exoad/Clic/releases/download/v1.1.1F/ClickGame2.jar)

[ . . . ]
___
## Buttons
`You use buttons to interact with the program and is the main focus of the program.`

![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/unknown.png) = This is the main button, you click this to get more clicks MANUALLY

![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/savebtn.png) = You use this button to save your progress (Although there is autosave)

![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/rndcolor.png) = Want to change the colors of the buttons in the program? Press this button to randomize the colors!

![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/rst.png) = Destroy all your saves (Yes, this destroys the save files)

![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/upgrd.png) = When you reach a certain amount of clicks, you will be able to upgrade the amount of clicks you get per click

![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/help.png) = This button will open a panel: ![](https://raw.githubusercontent.com/exoad/Clic/assets/1.1.1f/opnbrwe.png) That will link you to this page in your default browser

___
## Interface

`Interfaces are mainly the text and icons that appear from actions performed either from buttons or other means`

![](https://raw.githubusercontent.com/exoad/ClickGame/assets/news.png) = This is the random blurb interface, a new text will show after a few seconds. It is located under the Reset Button. Currently, these are all the available texts: (count > undefined)
1. That is a lot of Clicks!
2. Keep Clicking! 
3. Is there an end? 
4. Never stop clicking 
5. Clicking...Clicking...
6. Click Click Click
7. Make sure to save your progress! ;)

![](https://raw.githubusercontent.com/exoad/ClickGame/assets/event-interface.png) = This is the event manager where it tells the user (you) to do things. On the first launch with no old data, it will display `Click the button` and after that it will switch to displaying the current click count. (count >= 0)

![](https://raw.githubusercontent.com/exoad/ClickGame/assets/upgrade-manager.png) = This is the upgrades manager where it will tell you how many upgrade(s) you currently have. By upgrades, it means how many clicks you are getting per click. (count > 0)

![](https://raw.githubusercontent.com/exoad/ClickGame/assets/upgrade-cost-handler.png) = This is the interface to display how many clicks you need for the next upgrade to be able to be purchased. (count >= 100)

![](https://raw.githubusercontent.com/exoad/ClickGame/assets/click-obj.png) = This is the interface to display an objective. After achieving the objective, it will go up and the user (you) will receive a reward that is `currentobj / 5`. (count >= 50)

![](https://raw.githubusercontent.com/exoad/ClickGame/assets/schedule.png) = This is the maintainer/scheduler. It displays debug text relating to certain events like a game save or a progress reset.

___
## Mechanics 

`Autosave` = Your current clicks and progress will be auto saved without you having to press the save button. This feature only happens every 4-6 seconds. It is always on.

`Help Panel` = Currently for this version, when the Help Menu button is clicked, it will open this panel where you can click the View in browser button to view this page in the browser.
