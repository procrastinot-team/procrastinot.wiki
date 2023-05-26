# Summary for Spring 7 (half-way point)

## Anirudhh (Scrum master)
Finished the destabilisation tasks which I was unable to do previously because of my Y Combinator interview (which I find extremely important for my future). I implemented the OffersScreen fragment, which allows coaches to apply to coach a habit where coaching is requested. This was a very time-consuming task, as I had to refactor the habit entity and create a new firebase /habits directory (so that I could read/write from any user. Once this database refactoring was done, I still had to implement all the different behaviours between the Offers and Requests screens, which was time consuming (detailed under the PR description). Examples of behaviours implemented is e.g. deleted the shared habit when a coach is selected. Disabling the "apply" button once a coach has applied to coach a habit. Displaying habits that are not from the current user. Overall, very time-consuming and a complex task to get all the callbacks to function correctly. Finally, I wrote tests to test the functionality of the implemented code and increase the code coverage. I also did some PR Reviews where I gave detailed feedback.

## Mak
I finally managed to test the TakePhotoActivity with 81% coverage. It was really hard and it took me way more than expected. I worked on it in total 16h, which was way over my budget for this sprint. I also did a review for David's PR and got my PR reviewed by by Arnie. I was satisfied by how the review process went for my branch, but also for David's. I had a lot of issues with miss-configured dependencies and merging of the master branch by rebasing. It was not fun at all and I thought I will not be able to resolve it, but finally I succeeded. Overall, very satisfied with the sprint.

## Mateo
During this sprint, I was assigned to improve the coverage of FeedFragment. This task was very tedious and hard, and I didn't manage to succesfully implement it. I spent many hours trying different things, looking all over the internet but I couldn't find a way to test that class. It would always give some kind of error, and when it didn't, it would just fail the tests on Cirrus CI. And when you are trying to debug your tests so they pass in Cirrus it takes a lot of time. Overall I'm pretty unsatisfied because I didn't help my team with my performance even though I spent the hours trying.

## Jorge

## David
I finished the task that I started the last sprint, refactoring and improving the maintainability of Profile Activity, and tested everything that was possible to test. I was very surprised when I found out during the evening that we are still at 73% and nobody was trying to improve it further, so I spend the whole night attempting to increase as much as possible. I successfully added the Firebase emulator which helped me to increase the coverage further for the Firebase implementation code.

## Enrico