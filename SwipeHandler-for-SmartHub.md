
## Class Diagrams
https://github.com/ramzouza/Simple-Camera/wiki/Architecture

## Story
Name: SwipeHandlers for the Smart Hub

Story: As a camera user, I want to be able to access the SmartHub by swiping right and going back to the main menu by swiping left.

Story Points: 7

Priority: Medium

Risk: Medium

Ideal Time: 4 hours

## Unit Tests
## Acceptance Tests
| Step | Test Steps	| Expected Results| Actual Results	| Status|
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|1|Open SimpleCamera application|  opens      | opened | pass |
|2|Click the settings icon (gear)| opens       | opened  | pass  |
|3|Click the SmartHub icon | opens       |  opened | pass  |
|4|Select the QR Scanner lens|  opens | opened  |pass   |
|5|Scan a QR Code| scan and recognize     | scanned and recognized | pass  |
|6|Pop-up appears with the URL of the code| pops up        | appears  |  pass |
|7|User decides to follow the URL to their default browser or return to the smart hub | proceed/cancel (user input)         proceed/cancel | pass  |

## Demo Steps
1. Open application.
2. Swipe right to enter the Smart Hub. Swiping right again will not bring the user back to the Main Menu.
3. Swipe left to return to the Main Menu. Swiping left will not bring the user to the Smart Hub.

## Mock-up
To access the SmartHub

![](https://imgur.com/EM413rn.png)

To return to the Main Menu

![](https://imgur.com/mM7fBaq.png)



## Linked Commits
https://github.com/ramzouza/Simple-Camera/issues/33

Story Id: #33

