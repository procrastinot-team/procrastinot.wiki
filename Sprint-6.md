# Summary for sprint 6

## Mak Fazlic (Scrum Master)
For me the sprint was good overall, we were discussing a lot in the group we have coordinated the destabilization sprint correctly. The problem I had was testing the camera, I succeeded in the end but when trying to merge i get -0,4 difference in test coverage and I can not merge. I am not sure what to do in this case. I will bring it up during the Stand-up this Friday to see how I can resolve this. Other then that we made a great progress and I will present the work on Friday.

## David
After successfully coordinating the destabilization sprint issues, I found an interesting design on Dribble which I successfully replicated. The problems started when I tried to refactor the ProfileActivity, it had the worst maintainability and it was very hard to read and navigate. It took me longer than I expected and later I am having a lot of problems with the CI, for some reason the tests are failing saying that some views are not visible, but they are passing when I run them locally on my laptop.

## Enrico
The destabilization part of the sprint was fine, I completed my first task in a short time without any blocker. Later instead, I moved to testing, which raised once again a lot of problems, in particular when trying to mock behavior is very hard to manage to get some parts of the code, and in particular we have a problem when it comes to use some third party (for instance mockk, roboletric or Mockito for static classes) which is to be discussed as it might be a blocker when trying to improve the overall coverage. Apart from that, I could increase a bit the coverage, but lot of time was lost trying to test and in particular in mocking.