- [x] TA sign-off

## Class Diagrams
https://github.com/ramzouza/Simple-Camera/wiki/Architecture

## Story
Name: Detect Object

Story: As a camera user, I want to be able to scan and detect any object so that I can learn more about it.

Story Points: 20

Priority: High

Risk: Medium

Ideal Time: 12 hours

## Unit Tests

## Acceptance Tests
| Step | Test Steps	| Expected Results| Actual Results	| Status|
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|1|Open SimpleCamera application|  opens      | opened | pass |
|2|Click the settings icon (gear)| opens       | opened  | pass  |
|3|Click the SmartHub icon | opens       |  opened | pass  |
|4|Select the detect object lens|  opens | opened  |pass   |
|5|Take a picture of the desired object| scan and recognize     | scanned and recognized | pass  |
|6|Pop-up appears with a short description, JSON data, and link to wikipedia| pops up        | appears  |  pass |
|7|User decides to follow the URL to their default browser or return to the smart hub | cancel/JSON/Wikipedia (user input)        | cancel/JSON/Wikipedia | pass  |

## Demo Steps
1. Open application.
2. Press the 'Smart Hub Button' to enter the smart view. 
3. Select the detect object lens.
4. Click the 'action button' to scan the object in the view. 
5. If the object is recognized, a pop-up goes on screen displaying the name of the product in question.

## Mock-up
![](https://i.imgur.com/76QKaqy.png)


## Linked Commits
https://github.com/ramzouza/Simple-Camera/issues/12

Story Id: #12

