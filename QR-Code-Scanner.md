- [x] TA sign-off

## Class Diagrams
https://github.com/ramzouza/Simple-Camera/wiki/Architecture

## Story
Name: QR Code Scanner

Story: As a camera user, I want to be able to scan bar codes so that I can be automatically redirected to websites.

Story Points: 10

Priority: Medium

Risk: Medium

Ideal Time: 8 hours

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
|7|User decides to follow the URL to their default browser or return to the smart hub | proceed/cancel (user input)        | proceed/cancel | pass  |


## Demo Steps
1. Open application.
2. Press the 'Smart Hub Button' to enter the smart view. 
3. Select the bar code lens.
4. Click the 'action button' to evaluate the QR code in the view. 
5. If the QR code is valid, a pop-up goes on screen asking if you want to visit the site.
6. Click Ok to visit the site.

## Mock-up
![](https://i.imgur.com/nuu1ba5.png)


## Linked Commits
https://github.com/ramzouza/Simple-Camera/issues/2

Story Id: #2

