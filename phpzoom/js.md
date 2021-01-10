# API Documentation

## /zoom/public/js/index.js

function | comment
--- | ---
selectors() | return a string of games button selectors.
zoomflagCheck() | This is unfinished or unnecessary.
xhrData() | create a `new FormData()` and put data in it.
getAccessToken() | open a new window to get access token.
assignment() | Assign values to some variables.
runOnce() | it was named 'start()' and changed it to `runOnce()` cause we have `beforeStart()` do `mousedown` event bind.
getUser() | ajax to get user data and save user data.
genIframe() | create iframe.
appendIframe() | append iframe to `document.getElementsByClassName('gamePanel')[0]`.
serialize() | Data format conversion.
changeGamePanelStyle() | change `div.gamePanel` css style.
createDialog() | create dialog modal to sign in to start of game.  Can adjust for individual sign-ins.
removeDialog() | remove dialog.
changeLang() | when user change language.
renderLangs() | render languages to the page.
queryLangs() | query languages from backend API.
startZoom() | start Zoom get zoom configuration from backend.
lunchMeeting() | zoom configuration is ok and lunch meeting. (mispelled launchmeeting - but left it because it's kinda fun :)
shareLink() | create and append share button to the page.
copyToClipboard(text) | copy text to clipboard.
parseQuery() | parse url parameter.
beforeStart() | call before start to handle some user want join a game.

*NOTES: 
- event listener script for start button around 172/185 right before startZoom method.
- notice absolute addresses at 21 for languages.  Need to update if migrated to another URL/app.

## /zoom/public/js/meeting.js

function | comment
--- | ---
joinMeeting | call SDK ZoomMtg.someFunction() to start meeting.
removeDivPhone | modify zoom GUI to remove some button or feature we don't need.
parseQuery | parse url parameter.