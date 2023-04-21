# Summary for sprint 3

## Enrico
During this sprint, I implemented the displaying of the habits list on the profile view. Implementing it was a struggle, in particular when coming to testing I spent a day on it and couldn't figure it out, due to  Then I moved on to add the name on the registration with email, and then display it in the profile view. There, everything was fine. Finally, I added the edit mode to modify the user's name and email (and in the future the profile picture, which I'll implement during the next sprint). There, everything is fine, though I have a problem to be solved with testing related to anything that I'll have to discuss with the team as it got me stuck as I couldn't find a way to mock the FirebaseAuth class and it's essential to mock user behavior in the ProfileActivity.

## Mateo


## Mak Fazlic
Implementation of the screen when we take a photo and save it to firebase upon receiving the notification was successful. Implementation of the tests was done also and works on the physical device and android studio emulator. All of this took approximately 8h (+4h for firebase) as stated in the issue when I closed it. A huge blocker was the fact that cirrus-ci does not want to test the camera correctly (Probably due to it being emulated in the cloud). I spent an extra 8h on it and there was simply no solution to this particular bug I encountered  (or at least I could not find it). I asked in discord, asked the team, Google, ChatGPT. I could not run the tests in the cloud. For the sake of merging I had to comment them, but you can still see them and potentially we can put more time into this in the next sprint, but for this one I ran out of time. In case you want to grade the tests, you can check the TakePictureTests class, they are fully implemented there. Once this error is solved (if ever) the coverage should increase a lot.


## Jorge
This sprint I implemented a core component of the social part of the app. Although it initially seemed like a good idea, it turned out to be too soon for it, considering the Firebase database was not consistent with the data models and I had to make some workarounds to get a first version working. We also have to start populating the database with some sample data that will follow the final scheme and standardise them across the app.  My time estimates were off, this time one of them took less than expected, which is a good sign, but the other ended up taking a lot longer than expected due to inconsistencies in our Firebase model, which we have agreed to fix asap. After struggling for a while, thanks to Mateo who had done similar work for his task, I was able to get the Feed working with Firebase data, although that meant the tests had to be redone and I was already overtime and after another hour or so I like it wouldn't be a trivial thing to solve. I had merged a previous static version and left the soon to be tested version as a draft PR, to avoid decreasing the coverage further, which is getting to concerning levels, especially from the end of last sprint onwards, going from ≈70% to a bit over 50%.


## Anirudhh
Connected the Search Activity to the Firebase "/usernames" path in Firebase Database, so now instead of using hardcoded values it retrieves information from the database. I removed the upload image activity classes, since this was no longer used. However, the tests failed after this (although locally running the tests did not fail), tried debugging but was unable to find the root cause. Repushing fixed this for some reason, but 2 hours time wasted trying to fix this. I spend the rest of my time trying to code a getHabits function (to replace the getHardcodedHabits function, however had difficulty retrieving a list as the list returned was always empty (before the habits could be retrieved from Firebase). Tried to use Future but this froze the app. Tried to implement callbacks but wasn't able to get this working and this would complicate the existing activities. These past 2 weeks have also been very tough as I had a bad accident and fractured my left ankle and sprained the right, so was completely bedridden :// It meant I fell behind with all my work and wasn't able to do as much as I'd hoped this weekend.

## Mateo (Scrum Master)

## Overall team
