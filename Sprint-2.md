# Summary for sprint 2

## Enrico
I had to implement the registration and login views, which I thought would have taken me a short amount of time but I lost quite some time cause I first implemented it with regular .xml layouts instead of using jetpack compose, and switching took a lot of time.
Furthermore, I'm stuck to figure out how to mock auth to test it, so it will shift to the next sprint as my time is already over.

## Mateo
I have been working on creating two screens: the "Create a habit" screen and the "Display habits" screen. While working on the "Create a habit" screen, I faced some difficulties due to my inexperience using jetpack compose. Additionally, I had issues with testing because the emulator on the cloud uses a small screen, and sometimes it requires scrolling to interact with items. As for the "Display habits" screen, it was relatively straightforward, but I faced some problems with testing, it looks like some of the habits from the bottom are not being found.

## Mak Fazlic
I worked on the interactions with firebase from the habit creation interface. I successfully completed the task, but I still lack some Auth information to finalize this task completely. Testing was a big problem as the emulator did not work at first, but later I managed to get it running and also set it up within the test environment. Tests with the emulated firebase realtime database instance worked locally, but I am yet to push them and make a pull request. This is because the testing that is done when the pull request is made has no access to the emulator database. I will work on solving this next week.

## Jorge
I have worked on the main layout of the app this sprint. During the first week, I had a less code-heavy task which was to create a mock prototype to illustrate the different functionalities and screens we want the app to have. It was useful to discuss future tasks and development with the rest of the team. After that, it was a matter of translating the overall scheme to Android Studio, a task that took more time than expected considering the abnormalities of combining a Drawer and a BottomNavigationView. In any case, I managed to complete it on time. It was unfortunate that since it was such a big change, a lot of the team's tasks had to be reformatted to the new scheme; but I informed the team ahead of time so they could make the necessary changes to their tasks. I also managed to update our navigation tests to the new app structure which I think is good. Finally, I was able to help a teammate who was stuck with CI issues and we could resolve it quickly, which was great.

## ???

## David (Scrum Master)
Hard to find a timeslot that fits everyone, but we managed to solve it. The person who can't attend the meeting writes what he did, what he will continue doing, and if he has any problems or blockers. I had a lot of struggles with testing the notification part, but I managed to find a way, but it doesn't pass the checks on CirrusCI, which unfortunately stops the issue from getting merged. I definitely spend more than 16 hours on development, due to the testing problems and a lot of merge conflicts after the master branch was updated. I had to solve conflicts more than two times for three PRs and it took a lot of time since everything was changing constantly.

## Overall team
