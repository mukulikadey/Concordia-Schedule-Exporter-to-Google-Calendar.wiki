Slack Conversations:
February 5th – February 15th

All channels are included (Frontend, backend, testing and general)

Backend channel:
Channel history
  [2017-02-07T04:07:08Z] mukulika.dey: Hi Mukulika,
Your questions was forwarded to me.
Would you be able to meet with me next week to explain exactly what you and your colleagues are trying to do as well as what the data requirements are. I need a better understanding of the projects before we can give this a go on our end.. 
Would you be able to meet with me Monday Feb 13th at 10:30 or 11:00 ? if not, let me know what other time might work for you.
Thanks,
  
  [2017-02-07T04:07:39Z] samratdebroy: ooooooooooooooooooooooooooooooooooooooooooooooooooooh That's great news!
  
  [2017-02-07T04:08:31Z] mukulika.dey: I will go speak Monday then. But guys I would really need you still work on data mining this week, because next Monday even if it works out, it'll give us very little time.
  
  [2017-02-07T04:08:49Z] mukulika.dey: Just to be on the safe side.
  
  [2017-02-07T04:09:34Z] samratdebroy: I honestly really think Data mining should be pushed to next sprint and that we should first put into place the infrastructure relating the FireBase DB to our Website
  
  [2017-02-07T04:10:11Z] mukulika.dey: Also if you guys can tell me if there are any specific requirements that you guys may need, let me know! I will mention it to them on Monday.
  
  [2017-02-07T04:10:44Z] mukulika.dey: Hmmm okay sounds good.
  
  [2017-02-07T04:11:05Z] samratdebroy: Yup I'll add a subtask of coming up with specific data requirements to request
  
  [2017-02-07T04:11:41Z] mukulika.dey: Alright thanks!
  
  [2017-02-08T22:11:27Z] samratdebroy: I think this is a good tool for Web scraping. <https://scrapy.org/> It's python based though.
  
  [2017-02-10T14:40:40Z] gab: Seems we can run python script from javascript using Ajax
  
  [2017-02-10T14:40:44Z] gab: <http://stackoverflow.com/questions/15151133/execute-a-python-script-on-button-click>
    ---------------
    | Attachments |
    ---------------
    Execute a python script on button click
    http://stackoverflow.com/questions/15151133/execute-a-python-script-on-button-click
  [2017-02-10T14:41:30Z] coreylevine: What language are you coding the backend stuff in?
  
  [2017-02-10T14:41:47Z] gab: The web scraping stuff will be done in python, everything else in JS
  
  [2017-02-10T15:16:10Z] samratdebroy: <https://firebase.googleblog.com/2014/04/best-practices-arrays-in-firebase.html>
    ---------------
    | Attachments |
    ---------------
    Best Practices: Arrays in Firebase
    https://firebase.googleblog.com/2014/04/best-practices-arrays-in-firebase.html
  
  [2017-02-10T15:50:27Z] samratdebroy: I think we need to rethink our array structures... 
<https://www.firebase.com/docs/web/guide/saving-data.html#section-push>
  
    ---------------
    | Attachments |
    ---------------
    
    Saving Data - Firebase
    https://www.firebase.com/docs/web/guide/saving-data.html#section-push
    
  
  [2017-02-12T21:41:52Z] mukulika.dey: <@U3VTHE5U6> <@U3UG2TZB2> Guys, I'm going to Birks tomorrow morning. If I understand correctly, you guys need the access to Concordia's course database. No student information is required, so they know we are not dealing with students' private information. Do you guys have any specific requirements that you'd like me to mention to them? Let me know. Thanks.
  
  [2017-02-12T21:44:38Z] samratdebroy: So ideally, for each course we would have : 
*instructor name*
*instructor email*
*room number*
*section number*
  
  [2017-02-12T21:45:16Z] samratdebroy: then we'd have the timetable for each course 
( time and date of each individual class)
  
  [2017-02-12T21:46:28Z] samratdebroy: And we really only need this information for one semester at the very least for demo purposes. They can give this info to us through a .csv or an api (whatever will get them to agree)
  
  [2017-02-12T21:47:52Z] samratdebroy: The instructor email isn't ABSOLUTELY needed, it's just it will make our lives easier later on so that we can automatically assign some users with higher auth rights (such as TA and Professor accounts).
  
  [2017-02-12T21:51:29Z] mukulika.dey: Okay perfect. Thanks! I'll keep you guys posted tomorrow!
  
  [2017-02-12T21:54:31Z] samratdebroy: At what time are you going tomorrow?
  
  [2017-02-12T21:55:11Z] mukulika.dey: The meeting is at 10:30, so I'll go to school a little before then.
  
  [2017-02-12T21:56:15Z] samratdebroy: ahh, if it was after 11 I could've joined you :confused: would have been good to have gab or me there in case they asked any database specific stuff.
  
  [2017-02-12T21:57:46Z] mukulika.dey: Yeah I know, I was planning on asking one of you to join, but I know this week is super hectic for you both.
  
  [2017-02-12T21:58:26Z] samratdebroy: It's just because we might have a quiz during our 10:15 tutorial
  
  [2017-02-12T21:58:39Z] samratdebroy: I could join you after the quiz (if there is one)
  
  [2017-02-12T21:58:58Z] mukulika.dey: Anyways I'll do my best to answer all the questions lol but I think they just want to have a general idea of what we're trying to build, to make sure we don't need any private information from them.
  
  [2017-02-12T21:59:07Z] mukulika.dey: Okay perfect sounds good :slightly_smiling_face:
  
  [2017-02-13T16:32:10Z] mukulika.dey: Hey Guys! So I spoke to the guy at birks, and he said that he can provide us with a .csv file with all the courses offered in Winter 2017. I emailed him with all the necessary fields, including: Name, section, room, and time. He's not sure if he can provide us with the instructor's email, but he will get back to me on that. We might need to sign an NDA, but he will confirm with me soon. We should be getting the csv hopefully by the end of this week. :slightly_smiling_face:
  
  [2017-02-13T16:32:41Z] gab: Wat so we don't need to do web scraping
  
  [2017-02-13T16:33:31Z] mukulika.dey: No prolly not. We should hold it off for now. 
  
  [2017-02-13T16:34:11Z] mukulika.dey: Sam will update you with all the details :) 
  
  [2017-02-13T16:52:23Z] samratdebroy: So since we're going to receive the .csv file sometime by the end of this week, we should put off the web scraping (possibly indefinitely). We can look in to implementing other basic backend stuff that aren't dependent on a completely populated database. We can do this using the existing DB of manually inputted entries.
  
  [2017-02-13T16:54:50Z] senagav: I made the function to query the database users based on id to get their courses.
  
  [2017-02-13T16:56:48Z] senagav: Ill push it to a branch and you can look at
  
  [2017-02-13T16:57:11Z] samratdebroy: Some of the things we need to implement:
- *Allowing users to subscribe/unsubscribe to specific sections* (  so they could input a course number in a text box and we retrieve the available list of sections and they choose the ones they want)
- *allowing TAs (and Profs) to update the "description" field of individual classes*
- *Displaying the list of courses they are subscribed to*
- *Connecting their subscription list to the Calendar* in the /scheduleGen page
  
  [2017-02-13T16:58:05Z] samratdebroy: All of these can be done with the current database (assuming we don't restructure our DB after receiving the .csv file)
  
  [2017-02-13T21:45:08Z] mukulika.dey: <@U3TTSUCPK|mukulika.dey> uploaded a file: <https://soen-341team.slack.com/files/mukulika.dey/F447TS0FK/encs_2164_schedule_7265.xlsb|ENCS_2164_SCHEDULE_7265.xlsb> and commented: The excel file with the list of courses. I forwarded the email to your emails.
  
  [2017-02-13T21:48:12Z] gab: That's awesome!  

Frontend Channel:

Channel history
  [2017-02-12T02:28:10Z] mukulika.dey: Guyss Monday, what time should we meet to work on the calendar?
  
  [2017-02-12T13:36:09Z] jonathan: after you guys do your demo with the T.A for 346?
  
  [2017-02-12T17:33:06Z] brojam: Sounds gppd
  
  [2017-02-13T21:21:09Z] regina.kandiah: I think this is a bug(unless this is only happening to me lol): When you open the localhost:3000 for the first time and you are already logged in then the background picture does not show up. However after logging out and re logging in, it works
  
  [2017-02-13T21:21:35Z] regina.kandiah: can you guys check if it's the same case with you.
  
  [2017-02-13T23:20:25Z] mukulika.dey: Regina, the change has been made. I pushed it and created a pull request.
  
  [2017-02-14T02:21:47Z] regina.kandiah: okay ill check it out
  
  [2017-02-14T23:16:44Z] coreylevine: Which languages are you guys using for frontend?
  
  [2017-02-14T23:17:49Z] coreylevine: I think we may have a bit of a problem because travis can only test javascript and node.js so everything you add in the frontend languages fail
  
Testing Channel:
Channel history
  [2017-02-06T20:59:37Z] regina.kandiah: <@U3U0MS933|regina.kandiah> uploaded a file: <https://soen-341team.slack.com/files/regina.kandiah/F410XDSG0/a_test_harness_file__test_html__which_references_your_tests__code__qunit_js__qunit_css_and_any_other_dependencies_your_code_might_have_.html|A test harness file (test.html) which references your tests, code, qunit.js, qunit.css and any other dependencies your code might have.>
  
  [2017-02-07T04:41:15Z] regina.kandiah: <https://www.youtube.com/watch?v=EaFovv7wELY&amp;feature=share>
  
    ---------------
    | Attachments |
    ---------------
    
    React JS Understanding Testing using JEST Test utilities
    https://www.youtube.com/watch?v=EaFovv7wELY&amp;feature=share
    
  General Channel:

Channel history
  [2017-02-06T02:02:50Z] mukulika.dey: Reminder: Meeting tomorrow 2-2:30 pm. I will let you know about the meeting location tomorrow.
  
  [2017-02-06T17:51:33Z] mukulika.dey: Guys let's meet at the standing area on the 9th floor near the vending machines - it's a short meeting
  
  [2017-02-06T19:03:44Z] jonathan: Where are you <@U3UG2TZB2> <@U3VTHE5U6> 
  
  [2017-02-06T19:03:54Z] samratdebroy: oops thought it was at 2:30
  
  [2017-02-06T19:04:01Z] samratdebroy: im right next door
  
  [2017-02-06T19:04:17Z] samratdebroy: room h966
  
  [2017-02-06T19:04:21Z] samratdebroy: gimme 2 seconds
  
  [2017-02-06T19:05:07Z] samratdebroy: I also possibly may have fucked up and told gab that the meeting was at 2:30...
  
  [2017-02-06T19:05:20Z] mukulika.dey: ....
  
  [2017-02-06T19:05:51Z] mukulika.dey: he's already here
  
  [2017-02-06T19:05:55Z] mukulika.dey: you fucked up my friend
  
  [2017-02-06T19:26:38Z] jonathan: mukulika.dey: we going to 10th
  
  [2017-02-07T03:04:20Z] mukulika.dey: Hi Guys, I re-wrote/organized the issues for sprint 2 in the following google doc. Please verify that it is okay, so that I can make the appropriate changes on GitHub. If you can confirm by tomorrow morning, that would be great. Thanks :slightly_smiling_face: <https://docs.google.com/document/d/1y9rFasKys2CxYu1EcnP42Y5zi-2n7c868tuV__grND4/edit?usp=sharing>
  
  [2017-02-07T03:17:02Z] regina.kandiah: Looks good to me!
  
  [2017-02-07T03:36:22Z] samratdebroy: I think it all looks great! We just need to make sure all our user stories have descriptions in them :slightly_smiling_face:
  
  [2017-02-07T03:37:14Z] jonathan: The login in page and home page are two separate things so make them separate tasks 
  
  [2017-02-07T03:37:52Z] brojam: It's good. 
  
  [2017-02-07T04:03:45Z] mukulika.dey: Alright, issues are updated on GitHub. Meeting minutes 3 are also up on wiki.
  
  [2017-02-08T03:03:48Z] regina.kandiah: guys quick question..are you guys able to login with "Sign in with gmail" on a different browser like firefox?
  
  [2017-02-08T03:06:43Z] samratdebroy: Personally never tried it, but i don't see why not
  
  [2017-02-08T03:09:31Z] regina.kandiah: hmm ok
  
  [2017-02-08T03:18:59Z] regina.kandiah: never mind it works lol
  
  [2017-02-09T03:21:55Z] coreylevine: The testing environment for JavaScript is set up!
  
  [2017-02-09T03:22:03Z] coreylevine: We just merged it to master
  
  [2017-02-09T03:22:21Z] samratdebroy: Awesome! Good job :D
  
  [2017-02-09T03:23:03Z] coreylevine: Sorry about all the github notifications, we had a few complications so we had to delete and repush a bunch of stuff
  
  [2017-02-09T03:23:08Z] coreylevine: but now it works!
  
  [2017-02-09T04:13:22Z] samratdebroy: is the <mailto:soen341team1@gmail.com|soen341team1@gmail.com> Firebase account the one we use in our web app?
  
  [2017-02-09T04:13:40Z] coreylevine: Yup
  
  [2017-02-09T04:13:42Z] samratdebroy: or are we currently using someone else's database
  
  [2017-02-09T04:13:45Z] samratdebroy: hmm
  
  [2017-02-09T04:13:49Z] samratdebroy: okay then thanks
  
  [2017-02-09T04:13:53Z] coreylevine: At least I think it is
  
  [2017-02-09T04:14:38Z] samratdebroy: ohhh i just found the project
  
  [2017-02-09T04:14:39Z] samratdebroy: thanks
  
  [2017-02-09T20:43:09Z] mukulika.dey: Hey Guys! A reminder, we need to do planning poker for our user stories tomorrow. We'll do after our demo with the TA. Is that okay with everyone?
  
  [2017-02-10T02:29:10Z] samratdebroy: Quick question: Do you prefer the term "subscribers" or "attendies" for the list of people that are in a course
  
  [2017-02-10T02:29:28Z] samratdebroy: attendees*
  
  [2017-02-10T02:30:58Z] : 
  
    ---------------
    | Attachments |
    ---------------
    
     Do you prefer the term 
    
    
    
    
    
    
    
    
  
  [2017-02-10T02:31:25Z] brojam: Neither lol but out of those two subscribers since attendees is false cuz doesn't mean they show up to class. They are just enrolled in the class
  
  [2017-02-10T02:31:47Z] samratdebroy: damn... i messed up that poll
  
  [2017-02-10T02:32:05Z] samratdebroy: alright, me too
  
  [2017-02-10T02:32:11Z] samratdebroy: one person's input is enough for me
  
  [2017-02-10T02:34:06Z] senagav: Lmao what is that poll
  
  [2017-02-10T02:35:04Z] : 
  
    ---------------
    | Attachments |
    ---------------
    
    Do you prefer the term *subscribers* or *attendies* for the list of people that are in a course
    
    
    
    
    
    
    
    
  
  [2017-02-10T02:35:13Z] samratdebroy: that's how it was supposed to be
  
  [2017-02-10T03:20:14Z] samratdebroy: What;s the difference between reviewers and assignees on github pull requets
  
  [2017-02-10T03:22:49Z] coreylevine: <@U3VELBUCA|coreylevine> uploaded a file: <https://soen-341team.slack.com/files/coreylevine/F44A0J606/image_uploaded_from_ios.jpg|Image uploaded from iOS>
  
  [2017-02-10T03:23:16Z] samratdebroy: Thanks!
  
  [2017-02-11T23:05:22Z] samratdebroy: Tuesday I have a midterm that more or less will keep me occupied from 11:45 till 2:15 at least so I won't be able to be at the meeting if it has to happen before then.
  
  [2017-02-12T02:24:12Z] mukulika.dey: Guys, are you available Wednesday for a 20-25 min meeting? Let's say  1-1:20 pm ? We just need to discuss the user stories and the story points for sprint 3 before Friday.
  
  [2017-02-12T02:24:31Z] samratdebroy: Sounds good with me :smile:
  
  [2017-02-12T02:24:46Z] coreylevine: I can't, I have an appointment at 12:45
  
  [2017-02-12T02:25:06Z] mukulika.dey: What time does your appointment end?
  
  [2017-02-12T02:25:33Z] coreylevine: 2:30ish
  
  [2017-02-12T02:27:02Z] mukulika.dey: I can't between 3-4, so how about 4:30-5?
  
  [2017-02-12T02:39:01Z] coreylevine: That works!
  
  [2017-02-14T20:58:30Z] coreylevine: Hi guys,
Regina and I set up Travis so that now it passes for whenever you guys make a commit (unless your commit has syntax errors or breaks the build).
  
  [2017-02-14T20:59:00Z] coreylevine: When you write a string, make sure it has SINGLE quotes
  
  [2017-02-15T13:50:58Z] coreylevine: We need to make a burndown chart today
  
  [2017-02-15T13:51:44Z] coreylevine: And we need to plan for the next sprint
  
  [2017-02-15T13:52:01Z] gab: We have a meeting right?
  
  [2017-02-15T13:52:23Z] coreylevine: At 4 or 4:30 i think
  
  [2017-02-15T13:52:28Z] jonathan: ya the meeting is about what we are gonna plan for sprint 3
  
  [2017-02-15T13:52:33Z] jonathan: and muku said 4:30-5
  
  [2017-02-15T14:29:44Z] coreylevine: Does anyone understand this error im getting from Travis:
<https://travis-ci.org/mukulikadey/SOEN341-Group1/jobs/201880565>
  
  [2017-02-15T14:33:03Z] gab: Can Travis read jQuery?
  
  [2017-02-15T14:34:36Z] coreylevine: It can only read one language, so I set it to read JavaScript (Node.js) so originally I though that this would be an issue but it weird because this passes yesterday on Travis and only today it's giving me errors
  
  [2017-02-15T14:40:10Z] gab: Was that commit with the dollar sign there yesterday?
  
  [2017-02-15T14:41:27Z] coreylevine: Yes
  
  [2017-02-15T14:42:17Z] coreylevine: Does it say which file is missing the reference? I can't find the file
  
  [2017-02-15T14:42:53Z] gab: It's app.jsx at 25:7
  
  [2017-02-15T16:43:28Z] gab: Since I don't have class for the rest of the day, is it ok if I go home to study and be on slack for the meeting?
  
  [2017-02-15T16:45:31Z] coreylevine: Fine with me
  
  [2017-02-15T16:45:46Z] coreylevine: We can even skype u during the meeting
  
  [2017-02-15T16:46:47Z] samratdebroy: We can use <http://appear.in|appear.in> integration on slack
  
