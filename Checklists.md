# Checklists

## New Pull Request
 - [ ] My change builds
 - [ ] I tested my change
 - [ ] I use the "bttv_" prefix for all resources I propose
 - [ ] When adding a string I also added it to the `bttv.Res.strings` Enum and `res/values/strings.xml` (in `mod`) and `res/values/public.xml` (in `disass`)
 - [ ] If my change is significant enough, I added it to the CHANGELOG.md under `master`
 - [ ] I'll add myself and everyone else who contributed to this change to the contributors list using [all-contributors](https://allcontributors.org/docs/en/bot/usage)


## Update
> Only relevant for maintainers

 - [ ] Download new version ("new.apk")
 - [ ] Rename old version to "old.apk"
 - [ ] Run "update.sh"
 - [ ] Get a coffee
 - [ ] Change rename limit of inner repo ("disass")
 - [ ] Rerun merge ("git merge master")
 - [ ] Fix merge conflicts
 - [ ] generate new ids ([`build-companion`](https://github.com/bttv-android/build-companion/)`ids <path/to/public.xml>`)
 - [ ] generate patches (`BASE=update genmonke`)
 - [ ] commit, remove disass, run initworkspace
 - [ ] fix errors if any occur
 - [ ] install new Twitch Apk on emulator
 - [ ] test app
 - [ ] update base version in README
 - [ ] update version in AndroidManifest.xml (both in readable and number version)
 - [ ] update version on settings page
 - [ ] add new link to workflow
 - [ ] merge and release