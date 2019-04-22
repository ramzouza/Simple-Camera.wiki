- [ ] TA sign-off

## Class Diagrams


## Story
Name: Meme Generator

Story: As a camera user, I want to be able to create a meme from pictures in the gallery so that I can share it.

Story Points: 20

Priority: High

Risk: Medium

Ideal Time: 10 hours

## Unit Tests
## Acceptance Tests
| Step | Test Steps	| Expected Results| Actual Results	| Status|
|:----------------:	|-----------------------|------------------------------|------------------|--------|
|1|Open SimpleCamera application|  opens      | opened | pass |
|2|Click the settings icon (gear)| opens       | opened  | pass  |
|3|Click the SmartHub icon | opens       |  opened | pass  |
|4|Select the meme generator lens|  opens | opened  | pass |
|5|Click on 'add text' option| pop-up opens     | opened | pass  |
|6|Pop-up appears with text input, previews of fonts and button| pop-up enables user input | enabled  |  pass |
|7|User enters text, selects font and clicks 'done' | pop up disappears | disappeared | pass  |
|8|Meme text appears on image | text fragment appears      | appeared | pass  |
|9|Meme text (fragment) can be moved/personalized | moves  | moved| pass  |
|10|Click on 'save' options | confirmation appears| appeared| pass  |
|11|Click on 'back' options | closes and redirects back to SmartHub| closed and redirected| pass  |
|12|View gallery and assert that meme was saved | meme saves to gallery| meme saved| pass  |

## Demo Steps
1. Open application.
2. Press the 'Smart Hub Button' to enter the smart view. 
3. Select the meme generator lens.
4. Select an image from the gallery.
5. Tap on the image to add text.
6. Fill in the pop-up
7. Click 'done' option
8. Personalize text fragment
9. Click 'save' and/or 'done' options
10. Assert that image was saved to gallery (or not, depends)

## Mock-up
![](https://i.imgur.com/hFO9At7.jpg)


## Linked Commits
https://github.com/ramzouza/Simple-Camera/issues/15

Story Id: #15

