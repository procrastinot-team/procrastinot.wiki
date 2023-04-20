# Summary for sprint 3

## Enrico


## Mateo


## Mak Fazlic
Implementation of the screen when we take a photo and save it to firebase upon receiving the notification was successful. Implementation of the tests was done also and works on the physical device and android studio emulator. All of this took approximately 8h (+4h for firebase) as stated in the issue when I closed it. A huge blocker was the fact that cirrus-ci does not want to test the camera correctly (Probably due to it being emulated in the cloud). I spent an extra 8h on it and there was simply no solution to this particular bug I encountered  (or at least I could not find it). I asked in discord, asked the team, Google, ChatGPT. I could not run the tests in the cloud. For the sake of merging I had to comment them, but you can still see them and potentially we can put more time into this in the next sprint, but for this one I ran out of time. In case you want to grade the tests, you can check the TakePictureTests class, they are fully implemented there. Once this error is solved (if ever) the coverage should increase a lot.


## Jorge


## Anirudhh
Connected the Search Activity to the Firebase "/usernames" path in Firebase Database, so now instead of using hardcoded values it retrieves information from the database. I removed the upload image activity classes, since this was no longer used. However, the tests failed after this (although locally running the tests did not fail), tried debugging but was unable to find the root cause. Repushing fixed this for some reason, but 2 hours time wasted trying to fix this. I spend the rest of my time trying to code a getHabits function (to replace the getHardcodedHabits function, however had difficulty retrieving a list as the list returned was always empty (before the habits could be retrieved from Firebase). Tried to use Future but this froze the app. Tried to implement callbacks but wasn't able to get this working and this would complicate the existing activities. These past 2 weeks have also been very tough as I had a bad accident and fractured my left ankle and sprained the right, so was completely bedridden :// It meant I fell behind with all my work and wasn't able to do as much as I'd hoped this weekend.

## Mateo (Scrum Master)

## Overall team
