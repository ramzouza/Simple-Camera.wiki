- [ ] TA sign-off

## Class Diagrams
https://github.com/ramzouza/Simple-Camera/wiki/Architecture

## Story
Name: Hyperlink Scanner

Story: As a camera user, I want to be able to scan and detect any hyperlink so that I can visit that link without typing it in.

Story Points: 5

Priority: Low

Risk: Low

Ideal Time: 12 hours

## Unit Tests

## Acceptance Tests
| Step | Test Steps	| Expected Results| Actual Results	| Status|
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|1|Open SimpleCamera application|  opens      | opened | pass |
|2|Click the settings icon (gear)| opens       | opened  | pass  |
|3|Click the SmartHub icon | opens       |  opened | pass  |
|4|Select the hyperlink scanner lens|  opens | opened  |pass   |
|5|Take a picture of the desired hyperlink| scan and recognize     | scanned and recognized | pass  |
|6|Pop-up appears with a short description, copy to clipboard, and link to hyperlink| pops up        | appears  |  pass |
|7|User decides to follow the URL to their default browser or return to the smart hub | cancel/JSON/Wikipedia (user input)        | cancel/JSON/Wikipedia | pass  |

## Demo Steps
1. Open application.
2. Press the 'Smart Hub Button' to enter the smart view. 
3. Select the scan hyperlink lens.
4. Click the 'action button' to scan the object in the view. 
5. If the hyperlink is recognized, a pop-up goes on screen displaying the name of the hyperlink in question with a button to visit it.

## Mock-up
![](https://i.imgur.com/CfL40hR.jpg)


## Linked Commits
https://github.com/ramzouza/Simple-Camera/issues/4

Story Id: #4

