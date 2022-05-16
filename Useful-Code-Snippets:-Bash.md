## This is a collection of useful Bash snippets I've come across.

### Get real local account name... not any alias' that may exist
`currentuser=`/bin/ls -l /dev/console | /usr/bin/awk '{ print  }'``


### Bypass gatekeeper for a specific app
sudo xattr -rd com.apple.quarantine /Applications/example.app


### Get codesign for an app
codesign -dr - /Applications/example.app


### Load LaunchAgent Right Away

#### Unload the LaunchAgent so it can be triggered on re-install
/bin/launchctl asuser "${loggedInUserID}" /bin/launchctl unload -w "${launchAgentPath}"

#### Kill Nudge just in case (say someone manually opens it and not launched via LaunchAgent
/usr/bin/killall Nudge

#### Load the LaunchAgent
/bin/launchctl asuser "${loggedInUserID}" /bin/launchctl load -w "${launchAgentPath}"

### Redirect standard out to another file
command > /usr/local/Sweetwater/macOSinstall.log