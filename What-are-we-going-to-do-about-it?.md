### The plan
- Define a new version that we think might be a step in the right direction and that is also doable in the short term.

### The core purpose of the app
1. A place for relevant group discussions
2. A place to network and meet other practioners

### Why are our users not appreciating the value of our core purpose?
We analyzed [Technical Issues ](https://github.com/tctsy/Docs/wiki/Technical-issues)and did a survey that confirmed that our users are not appreciating the value, have usability issues, and do not find the UI enjoyable. We won't necessarily be able to address this in one go but perhaps we can head in the right direction.

### Minimum Better Version (MBV) or next gen
1. Fix some glaring UI/UX problems and get an Android version.
2. Enable some bio information in the profile. a. Interests and more during registration.
3. Create and Show activity
- Show N most recently active public rooms. 
- Send daily activity summary email to bring people back.
- Town Hall (August 31st) Meeting -- topic: "going online". Can we somehow use this event to drive people to all be online at the same time? Can we host the event using large group calls?
4. What else is achievable?

### What is the work involved technical to do this?
1. Update tctsy.chat with the latest server code
* Create a larger EC2 instance for production use
* Go through the setup yet again
* Create a docker image associated with our fork (still figuring out how to do this step)
* Push that image to Dockerhub
* Pull it to the production server
2. Update App Stores with branded Rocket.chat react native app
* Fork the repo
* Brand it TCTSY.Chat including pointing it to the tctsy.chat server.
* Test it
* Update the apple app store with the new version (beta test)
* Add it to the Android app store (beta test)
3. Test with a small group
4. Make some modifications as per the above plan and re-test.
5. Go live with TCTSY2

Question: can we use the Rocket.chat branded client for steps 3 and 4 so that they can occur in parallel with #2?

## Town Hall Meeting August 31
* Introduce video chat feature to the community by hosting town hall through TCTSY app
* Explain that any side conversations can be created through new channels - like "break-out rooms"
* Flo and Pete/Dad take notes during general convo and create relevant channels simultaneously

### To do this we need:
* Apply updates to TCTSY app (web version)
* Test out video chat capabilities/customize (?) 
 --can each channel host its own video call? multiple at once?

