# Summary for sprint 5

## Enrico (Scrum Master)

During this sprint, I implemented the profile picture displayed on the Profile View. To do this, I could work without any problem initially, but for some reason, when the work was nearly done, I encountered a problem with the branch not working and being not able to build, and after deleting and recreating it I could finally push everything without any problem, which is really unusual as the code was the same. Anyway, the time was over before I could get to the testing, but I worked on some of it and planned it for next spring as the coverage is now a real issue for the project. 

## Mateo 
In this sprint I worked on implementing the logic to add and remove followers, and to update the feed to display the posts from the following users. I splited each task to do one in each week, which was a good way to organize it to not be very stressed at the end of the sprint. I enjoyed working on these features, and also working with the UI to display the buttons of "follow", "unfollow" and "edit" depending on which profile you are on. I also spend some time to improve the code coverage, which is now meeting the requirements for the sprint.

## Mak Fazlic
Overall this sprint went very well, I had some issues here and there, but they were sorted out easily. I also managed to stay on track when it comes to time, and 2 tasks of 8h estimation, I completed in around 8h each. Another think is that I asked if I can switch the task for the second half of the sprint in our last meeting. I decided not to go with this and continued working on my planned task for this sprint. There were no major blockers and I am satisfied with the sprint. I did some extra reviewing for David this sprint, but I do not mind since it was usefull for me to learn from his code (I worked in the same activity).

## Jorge
I have been terribly busy these last two weeks but somehow I managed to complete both tasks before the sprint meeting, including testing, although the coverage didn't improve and I spent too much time on it (compared to the estimation). Most of it was due to having to learn how some things along the way by trial and error, but it will definitely help for future sprints where I hope to be more efficient. One of the core parts of the app, the offline functionality is almost complete, save for some features that do not exist in the app itself yet. I am still worried about the coverage, although I am fairly sure it has to do with previous tasks not having enough tests / having tests at all, which should be easy to fix if we work together on it.

## Anirudhh
Very busy this past two weeks, was also staffing at EPFL Open Days so my weekend was gone. Despite this, I was able to get the Habits to retrieve and display on the Summary Fragment of the Home Activity. I also wrote tests for this, although I had difficulty writing tests for Compose (which I have not done before) and need more time to do this. Overall, I spent a lot of time on the testing trying to get it working. I also aimed to improve the code quality, and created a separate branch where I created a viewModel for the HomeActivity which is shared with the Summary and Today Fragment (for retrieving habits/images from cache/firebase, although did not have time to merge it due to merge conflicts. Will merge it later on after sorting the merge conflicts and receiving a code review.

## David
I was focusing a lot on improving the maintainability and the testability of the username feature, but somehow the activity coverage was not being recognized on Code climate. It was saying that it has around 20% coverage and the lines are not covered, but there are tests covering them. I almost spent a lot of time trying to figure out how the test activity when it has extra and when it hasn't, for example, initiate the activity in the test without extra, and later somehow recreate the activity with extra to cover the other scenarios, but I was not able to do it. Other than that I also implement the updating of username from the profile activity.

## Overall team

The team worked well, we're now starting to focus on testing which is now slowly improving. We need to keep more attention on it as it can be a huge problem. But overall, we keep working properly and the project is coming along