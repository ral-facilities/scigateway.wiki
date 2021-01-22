# About
The Visual Studio Code _Live Share_ extension allows developers to collaboratively edit and debug code in real time. Developers can instantly and securely share opened projects, terminals and local running servers. Developers are able to see each other’s edits and selections in real-time.
# Installation
Make sure that you have VS Code (1.22.0 or higher) running on your machine. You can check the version by clicking on the _Help_ tab and then _About_.
1. Install the _Live Share_ extension from the marketplace. If you would like integrated voice calling, then install the _Live Share Extension Pack_ extension instead, which includes both the _Live Share_ and _Live Share Audio_ extensions.
2. Reload VS Code once the extension is downloaded. You can do this by pressing `Ctrl+Shift+P`, type `Reload window` and press Enter.
3. Wait for the installation to finish.
4. A _Live Share_ item will appear in the status bar once the installation completes.<br>[[/images/vscode_liveshare_screenshots-status-item.png]]
 
# Sign in
To be able to collaborate with others, you must sign into VS code _Live Share_. You can use your Microsoft or GitHub account to sign in. The sign in instructions below are using a GitHub account, however the process when using a Microsoft account should be similar if not the same.
1. Click on the _Live Share_ item in your status bar and select _Sign in with GitHub_. Alternatively, you can press `Ctrl+Shift+P` and type _Live Share: Sign in With Browser_ to get to the same place.
2. A notification may appear in the bottom right corner, if the browser does not open automatically, asking you to sign in using your web browser. Clicking on _launch sign in_ will automatically open a browser for you and redirect you to a GitHub page to complete the sign-in process.
3. Click the _Authorize VisualStudioLiveShare_ button and then click the _Open Visual Studio Code_ button from the prompt window that will appear.
4. VS Code will display a window asking you to allow the _Live Share_ extension to open a URI, click the _Open_ button.
5. VS Code may display another window if the firewall is blocking the _Live Share_ agent from accepting direct connections. Just click the _OK_ button.
VS Code should remember your sign in details so that you do not have to go through this process every time you reload it. 

# Sharing
A collaboration session will automatically be started when you first sign in, but if you are rather looking to join a session then follow the instruction in the [Joining](#Joining) section.
1. Before starting a session, make sure that you have the relevant project opened in your VS Code.
2. To start a collaboration session when there is not one active, Click the _Live Share_ custom tab from the VS Code activity bar and then click the _Share_ button from the Live Share viewlet that will appear.<br>[[/images/vscode_liveshare_screenshots-live-share-tab.png]]
3. A notification will appear in the bottom right corner stating the session is starting, and a subsequent one stating that the session has started and the invitation link was copied to clipboard. You will notice that the Live Share viewlet will change accordingly. The session URL allows other guest developers to join your session and collaborate, so send it to them using e-mail, Slack etc. 
4. (Optional) In that same subsequent notification, you will have the option to select for the session to be read-only. Selecting this will prevent guest developers from making any code modifications.
5. You will get a notification, once an invited developer guest joins your session, asking you to accept or reject them from accessing your collaboration session. You will start seeing their cursor appearing after you accept their request.
6. Do not forget to stop the collaboration session once you are done by clicking on the _Stop Collaboration Session_ icon in the Live Share viewlet.<br>[[/images/vscode_liveshare_screenshots-stop-collaboration-session.png]]
 
The Live Share viewlet allows you to see the list of participants in your collaboration session and gives you options to follow or request focus from participants, and even share [localhost servers](#Share-a-server) and [terminals](#Share-a-terminal).

## Follow
If you want to follow a participant as they move to different files throughout the project, you will need to follow them so that your editor can stay in sync with their currently opened file and scroll position. To start following a participant, click on their name in the participants’ list in the Live Share viewlet. The circle in front of their name will fill in to indicate you are following them.<br>[[/images/vscode_liveshare_screenshots-follow-participant.png]]

To unfollow a participant, simply click on their name again.

## Focus
If you want a participant to follow you as you move to different files throughout the project, you will need to get their attention. You can do this by clicking on the _Focus participants_ icon from the Live Share viewlet.<br>[[/images/vscode_liveshare_screenshots-focus-participants.png]]
 
Clicking this icon may result in participants automatically following you, however they may get a notification which states that you have requested their attention. They will need to click on _Follow_ to be able to focus on you.

## Share a server
Sometimes you may need to share a web application or other servers that are running locally with participants. _Live Share_ allows you to share local servers with all participants so that they can access the server you shared on their local machines. 

1. Select _Share server…_ from the shared servers list inside the Live Share viewlet.<br>[[/images/vscode_liveshare_screenshots-share-server.png]]
2. Enter the port number.
3. The sever should map to each participant’s localhost on the same port (unless that port was already occupied) therefore they can access the running server on their local machines at `http://localhost:3000` for example.
4. Do not forget to stop sharing your local server once you are done by clicking on the _Unshare Server_ icon in the shared servers list inside the Live Share viewlet.

## Share a terminal
Sometimes you may need to share a terminal with participants. _Live Share_ allows you do this so that both you and the participants can run commands and see the results.

1. Select _Share a terminal…_ from the shared terminals list inside the Live Share viewlet.<br>[[/images/vscode_liveshareshare-terminal.png]]
2. You will get a choice to select between _Read-only_ or _Read/ Write_ in the menu. Everyone can type in the terminal when the terminal is read/ write.
3. A shared terminal will appear under VS Code’s terminal tab that both the host and the participants will be able to see.
4. Do not forget to stop sharing your terminal by simply typing `exit` in the terminal or by clicking the _Remove Terminal_ icon in the shared terminals list inside the Live Share viewlet.<br>[[/images/vscode_liveshare_screenshots-remove-terminal.png]]
 
# Joining
There are two ways to join a collaboration session either by clicking the link sent to you or manually.

## Join by clicking the URL
1. Click the URL to the collaboration session that was sent to you and when prompted, allow you browser to launch VS Code by clicking on _Open Pick an app_ from the prompt window.
2. A Windows prompt may appear asking you to pick which application you would like to be launched, just select the _VS Code Live Share application_.
3. If not already launched, your VS Code will launch and a notification may appear in the bottom right corner asking you to sign in to allow other participants to identify you in the collaboration session. Just follow the steps in the [Sign in](#Sign-in) section.
4. You should be able to start collaborating now. Check the [focus](#Focus) and [follow](#Follow) sections for more information on how to follow participants or get their attention.
5. You can leave the session by clicking on the _Leave Collaboration Session_ icon in the Live Share viewlet.<br>[[/images/vscode_liveshare_screenshots-leave-collaboration-session.png]]

## Join manually
A collaboration session will automatically be started when you first sign in, but if you are rather looking to join a session then you need to end the session and join the session that you want.
1. If active, stop your collaboration session by clicking on the _Live Share_ custom tab from the VS Code activity bar and then click the _Stop Collaboration Session_ icon in the Live Share viewlet that will show up.<br>[[/images/vscode_liveshare_screenshots-stop-collaboration-session.png]]
 
2. Click the _Join_ button from the Live Share viewlet, paste the URL that was sent to you and press Enter.
3. You should be able to start collaborating now. Check the [focus](#Focus) and [follow](#Follow) sections for more information on how to follow participants or get their attention.
4. You can leave the session by clicking on the _Leave Collaboration Session_ icon in the Live Share viewlet.<br>[[/images/vscode_liveshare_screenshots-leave-collaboration-session.png]]

<br><br>
# Resources
https://docs.microsoft.com/en-us/visualstudio/liveshare/