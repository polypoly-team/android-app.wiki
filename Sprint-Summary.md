# Welcome to our pretty Sprint Summary!
---
## Sprint 1 (02/03 - 17/03)

## victor (vrooomer)
During this first sprint I was the _Scrum Master_ and it was quite difficult to make sure that everyone communicates and synchronize the whole team.
However it turned pretty well and even if not all of the tasks were done, the final work is pretty encouraging :)

Also, I had to create the welcome screen in `WelcomeActivity`, it should have taken me 5h but because it was the first time I worked that much with
Jetpack Compose (especially testing), it took me 8h.
My second task was to implement music, it was easier than I thought but a lot of features aren't there (yet, maybe in next sprints?).
I have a **bug** where the music stops with no reason at random times, I put that in the issues.

To conclude, I'd say that we had some issues with the PR and even if we do them, we never managed to agree on a way of merging them to the main branch. However we now have more experience and it will be an easier task for the next sprint.

~ v:)

## Khalil

I managed to implements features related to location these last two weeks:
- tracking current location
- tracking distance to arbitrary checkpoints
- counting distance walked

As well as a map overlay showing all the above.
No main difficulties were encountered, besides running out of time to work my second task, and deciding to produce more code that would implement a feature without thinking about technical debt. This will be fixed by next week.

## Hugo (Jharaxus)

I first implemented some backend data-structures to represent core concepts of the App.
Then I connected the app with Firebase to register User-related data in the database. To do that, I decided to split the list of user ids and the actual users' information into two separate objects in the DB to improve the access efficiency. However when doing that I had some issue to retrieve the list of existing ids which I will have to fix during the next sprint.
