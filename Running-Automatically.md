# Running kion-auth Automatically

## macOS

 1. On the machine where you have installed kion-auth, make a copy of [the launchd plist](https://github.com/hmrd-forpeople/kion-auth/blob/main/example.plist)
 1. Edit the path to kion-auth and the config file as necessary for your local setup
 1. Place the edited plist at `~/Library/LaunchAgents/kion_auth.plist`
 1. Run `launchctl load -w ~/Library/LaunchAgents/kion_auth.plist`

Now kion-auth will run automatically when you log in, and periodically afterwards to keep your aws credentials up to date!

## Linux

TBD

## Windows

TBD