### Technical Problems today:
Based on old code -- want latest Rocket.chat features
Not currently intuitive
Known bugs need to be fixed
No Android
Not running on JRI account
Support based too much on one person and knowledge in his head

### Non-technical problems:
No one engaging users
Develop a plan on how to engage people
Survey?
Learn reasons people do and do not use it

### The Work:
This doc describes the work that I think is needed this summer.

* Deploy chat server into an Amazon Web Services account owned by JRI -- it is currently owned by me.
* Need to get access to a JRI AWS account and can they give the Tctsy team access
* Learn how to monitor the service (including restarting the server) and document it so it will be easy for others.
* Learn and document all of the problems that have been reported with the iOS app and the web app and the wishlist of features for each version.
* Figure out which ones will be solved by upgrading the server to the latest version.
* Figure out which ones will be solved by upgrading the iOS app to the latest version. Note that the latest version is based on React Native and so runs on both iOS and Android.
* Fork the latest React Native version of Rocket.chat and change the branding of it so that it is TCTSY.chat branded.
* This is the current TCTSY github: https://github.com/tctsy.
* Deploy the new Tctsy.chat version to the iOS and the Android app stores.
* Use JRI account for the app stores
* Test and identify any issues.
* Work with Dave to roll out the new versions and report any problems that get reported.
* Document any problems and any new feature requests.
* Support users by answering their questions inside the chat application.
* Work with me to fix any critical problems.
* Engagement work
* See problems above
* Gather feedback from pilot
* Write and execute survey
* Design a plan for 1) features that app needs and 2) how to roll it out and make the most of it.

### Pre-project plan for the internship
I’d guess this all could get done working 30 hours per week for 8 weeks.

Week 1 is learning about the existing system and gathering inputs from the existing community?
Week 2 is moving the chat server into AWS account owned by JRI -- assumes Dave gets that created for you.
Week 3-4 is Forking the RN version and changing branding to TCTSY.chat
Week 5-6 is getting to the app stores and testing and identifying issues.
Week 7-8 is deploying and supporting users and fixing critical problems.

### Meetings:
We should also have weekly meetings with the three of us over WebEx or Google Meet to track progress.

### Questions:
Is it best to upgrade the current server and then snapshot it and then export to the new environment?
Is the size of the EC2 to blame for some of the hangs?
Do we waant to add some monitoring with automatic restart?
Research migrating an AWS EC2 from one environment/account to another. Is it easy? How many steps? Any risks? Ask Sing Li from Rocket.chat.
