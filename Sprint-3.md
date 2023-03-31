# Summary for sprint 3

## Enrico
During this sprint, I took care of three different tasks.
First, testing authentication was harder than planned as I immediately encountered a bug in testing the Toast messages being displayed when having errors in the authentication process (roughly 8h, though I signed only 6 to be the fairest possible).
Second, I moved on to display user's based values in the Profile view. There, the first part was straightforward but then, I started implementing the display of the list of habits and the real struggle started. In total, this task took me more than 5 hours and I really couldn't understand how to finish it and I will during the next sprint as it's way more complicated than planned.
Last, I set the storing of habits based on users and stored the users on registration. This was simpler, had just a small bug having to update the db with string uids, as Firebase Auth provides with such uids, but I could figure it out pretty fine. Unfortunately, I was nearly out of time before starting so in the end I couldn't test any further, though the process is already partially tested by the activities where I added code.

## Mateo
During this sprint I implemented 2 tasks.

The first task was to create the Today screen, this is the home page, what the user will see when he opens the app, the purpose of this screen is to give a quick summary of what the user has to do for today, and also show him some pictures of him doing some habits so he feels motivated to keep being disciplined. The most complicated part about this task was to play around with the times, and filter the habit that will come up next. Creating the UI was pretty straightforward, and I ended up estimating my time for this task very well.

The second task was to create a Calendar Weekly Screen, this task was very hard for me. I started by trying to create a calendar from scratch which obviously did not give good results. Then I realized, that it was insane to build a whole Calendar Weekly screen from scratch by myself, so I started looking for third party libraries. But I only found libraries from 9 years ago, and they weren't compatible anymore with our android version. Then I realized that some people forked a certain library from long time ago and mantain it so it could be used with newer android versions. Even then, it was still very complicated and messy to implement the calendar, and display the habits, which ended up taking much more time than expected. Even though, I have to say that this experience has taught me to investigate and analyze first a problem instead of just directly jumping into writing code. If I had first explored my options about how to create a calendar I probably wouldn't have wasted time trying to create a calendar by myself, and I could've got to the current solution much faster.

## Mak Fazlic
I implemented Hilt Dagger in our app, but I struggled a lot. In fact, I worked 8h one day, another 5h before the end of the sprint and in the week before 2 days on the weekend (approx 8-10h). This is because I simply did not understand enough to implement it in the best way. I added the dependencies and implemented some parts of the database such that Hilt injects it, but to have the database switched and do DI in tests, I did not manage to do

I looked at probably 50 blog posts and watch around 10-15 youtube videos. I can wrap my head around how it works, but I can not implement it in our project when it comes to tests. Also the docs that were shared on the discord did not help that much.

I talked to Jorge who was nice to join me on a call to help, but he also did not know a lot, so we did not get far. I also got on a call with David who was very helpful and knowledgeable about the topic so he helped me do the majority of my work.

To summarize, I wanted to fully implement what was given to me this sprint as, of course, my grade depends on it, but I could not complete it all. So, for the next sprint I decided to take some tasks which require a more general knowledge of the kotlin ecosystem, rather then Hilt which was in-depth and too complex for me as a someone new to kotlin.

## Jorge (Scrum Master)
This sprint has been productive for me, despite the fact that a lot of other deadlines came up with unfortunate timing. I worked on two independent tasks which will serve as building blocks for future big features in the app, I hope. I had some issues with the CI system, but was able to solve them as well. This sprint I managed to stay in time for the most part, although some revisions and testing always fall out of the estimation. Still, I might try to implement a single, larger feature along the two weeks instead of multiple smaller blocks, now the app is well underway.

## Anirudhh
This sprint was spent implementing the search page with a recycler view that is filtered based on the search querying. This took time as I spent a lot of time debugging the recycler view which was not displaying the data correctly. It ended up being a problem with the layout (and not to do with the bindings that I was using with the classes), it turns out the recyclerview had 0dp height since the constraint layout was taking up the full space in the frame layout. Once I fixed this I was able to resolve the problem and we now have a working search bar + toolbar :) Next steps would be to build up the users and connect it to the search database. I wrote tests as well for the search activity!

I also spent this sprint trying to correctly merge my code from last sprint (took me lots of time, trying to merge my previous code with the latest master branch updates). I also spent time trying to understand and fix the failing tests which is what prevented me from merging last time. I also wasted a lot of time trying to write tests for firebase for the UploadFirebaseActivity, but ultimately I gave up after spending ~5-6 hours on this. Since anyways my work from Sprint #2 (with the UploadPictureActivity) will have to be removed (as it will be directly integrated into Habits + Profile view, I decided that it does not make sense to pursue writing tests any further for this function. Any help from TAs would be much appreciated later on (on how to write tests for firebase).


## David 
I wasn't able to do anytime during the first week of the sprint. But I finished everything during the second week. I had a lot of trouble with the runtime permission testing, once the permission is enabled, it can't be disabled programmatically, and I also had some trouble with testing the native TimePickerDialog, but I managed to solve them. I also helped other teammates with their blockers. Other than constant testing struggles, this sprint was very smooth for me.

## Overall team
It was quite difficult to organize ourselves during the first half of the sprint, and therefore had to work harder during the second week. Because of this, we ended up maintaining the current reviewer roster, but have planned to update for the upcoming sprint. Overall, aside from the difficulties of trying to master and adapt to a new framework, the app development is progressing, even under difficult circumstances schedule-wise. All of us are really trying to do our best, and we have gone overtime as needed for the sake of the team. Hopefully for subsequent sprints we become more adapted to the workflow and stay inside the estimates as much as possible.
