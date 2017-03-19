Conversation: February 23 - March 18

Channel history
  [2017-02-23T21:48:35Z] samratdebroy: I tried adding the attribut onClick={this.addSection(sections_array[i].section)} inside the button, but as soon as I do that, it triggers a button click for every section in the array. The buttons get triggered every time I edit the value in the "Add Course" text box. As in if I'm trying to print ONE section name in the console, it prints out EVERY section name contained within a given course number EVERY SINGLE TIME I  edit the text field (even without pressing enter, a single keystroke seems enough to trigger all the buttons)
  
  [2017-02-23T21:48:51Z] samratdebroy: Anyone know why?
  
  [2017-02-23T22:07:23Z] samratdebroy: Nevermind, I got it working, just had to bind the function first for some reason. 
This helped: <http://derpturkey.com/react-pass-value-with-onclick/>
  
  [2017-02-24T00:12:37Z] samratdebroy: I made the add courses button functional. I have a reducer called addUserSections that returns a promise. I don't really need this for anything, so is it fine if I just return a null payload?
  
  [2017-02-24T00:16:37Z] senagav: I think there should not be a problem with that
  
  [2017-02-24T00:16:48Z] senagav: it looks awesome!, push it I want to tryyyy
  
  [2017-02-24T00:17:11Z] samratdebroy: do i push it now with the promise as my reducer payload?
  
  [2017-02-24T00:17:42Z] senagav: try it with returning null as a payload and see if it cries
  
  [2017-02-24T00:18:21Z] samratdebroy: kk
  
  [2017-02-24T00:24:17Z] samratdebroy: okay done, with the null returned payload
  
  [2017-02-24T00:24:52Z] samratdebroy: be careful though, I don't know how code will behave if users that have no courses use this.
  
  [2017-02-24T00:25:55Z] samratdebroy: I haven't really done any error checking yet, so Everything should be treated as super volatile / about-to-destroy-our-database-and-make-us-fail level dangerous
  
  [2017-02-24T00:31:30Z] senagav: lmao got it
  
  [2017-02-24T00:33:09Z] samratdebroy: Also, don't be afraid to let me know if my coding style is shit. I'm not used to this web stuff yet, so I wouldn't mind learning proper web coding conventions.
  
  [2017-02-24T00:38:58Z] senagav: We have no way in getting the course names to show instead of like the DEPT#NUM ?
  
  [2017-02-24T00:39:40Z] samratdebroy: IITS never included the course names in the .csv file they gave, so unfortunately no
  
  [2017-02-24T00:39:51Z] samratdebroy: Unless we manually populate those fields
  
  [2017-02-24T00:39:57Z] samratdebroy: ..... or webscraping ....
  
  [2017-02-24T00:40:23Z] senagav: ..... :runner::skin-tone-4: ....
  
  [2017-02-24T00:40:50Z] samratdebroy: Glad to see we both agree
  
  [2017-02-24T00:44:46Z] regina.kandiah: the sections that it shows for a course is that the section of the tutorial, lab or course?
  
  [2017-02-24T00:45:23Z] samratdebroy: It doesn't show any sections right now
  
  [2017-02-24T00:45:47Z] samratdebroy: I could set it up so that it displays every section you're subscribed to
  
  [2017-02-24T00:46:11Z] senagav: No, I think she means when you go to click to add a course the sections that appear
  
  [2017-02-24T00:46:24Z] senagav: are they lecture, tutorial or labs
  
  [2017-02-24T00:46:27Z] samratdebroy: ohhh, it's all of them
  
  [2017-02-24T00:46:31Z] senagav: yaa
  
  [2017-02-24T00:46:33Z] samratdebroy: they're mixed in
  
  [2017-02-24T00:46:59Z] samratdebroy: Gabriel was talking today about separating the lecture/tutorial/lab sections on different rows
  
  [2017-02-24T00:47:04Z] samratdebroy: I think that's a good idea
  
  [2017-02-24T00:47:36Z] senagav: Ya, I think so too
  
  [2017-02-24T00:47:40Z] regina.kandiah: ok yeah i agree we should seperate it
  
  [2017-02-24T00:48:21Z] regina.kandiah: real nice job peep!
  
  [2017-02-24T00:48:24Z] regina.kandiah: peeps*
  
  [2017-02-24T00:49:12Z] samratdebroy: Thanks :slightly_smiling_face: I don't really know anything front-end so I'll leave separating the sections to someone else.
  
  [2017-02-24T01:39:12Z] gab: Omg good job it's awesome
  
  [2017-02-24T02:17:14Z] samratdebroy: With the last push, everyone can now fill their homepage with courses, whether or not you were already in the 'users'  Database. This means us backend people will no longer be the only ones with a demonstrable home page.
  
  [2017-02-24T02:19:01Z] coreylevine: Dint merge this to master yet! I have to fix the Travis errors
  
  [2017-02-24T02:19:35Z] samratdebroy: Don't worry, we still have a longggggg way to go before this branch is actually completed.
  
  [2017-02-24T02:19:56Z] coreylevine: Loll, okk
  
  [2017-03-03T21:02:15Z] samratdebroy: When we store dates as keys in the timetable, should we continue to follow the structure from the .csv file given by IITS ?
  
  [2017-03-03T21:02:33Z] samratdebroy: They have it under the format YEAR-MONTH-DAY
  
  [2017-03-03T22:11:54Z] gab: Yeah we should
  
  [2017-03-06T18:08:31Z] samratdebroy: okay I might have gotten the lab section stuff to work, but I don't have time to verify everything since i gotta go prep for a lab
  
  [2017-03-06T18:08:44Z] samratdebroy: its on the timetableForLabSection branch
  
  [2017-03-06T18:17:18Z] senagav: I shall check it out 
  
  [2017-03-06T21:33:13Z] gab: We have databaseRW and DatabaseRW?
  
  [2017-03-06T21:34:10Z] samratdebroy: uhh.. <@U3UP6A3GV> , I think you wanted to merge the other branch into databaseRW, not make another branch
  
  [2017-03-06T21:34:48Z] senagav: hold up
  
  [2017-03-06T21:35:00Z] senagav: did we have databseRW or DatabaseRW
  
  [2017-03-06T21:35:08Z] senagav: i swear i thought it was DatabaseRW
  
  [2017-03-06T21:35:19Z] senagav: okay ill delete one lmao
  
  [2017-03-06T21:35:19Z] samratdebroy: database with a small 'd'
  
  [2017-03-06T21:41:10Z] senagav: do you guys care if I delete databaseRW and keep DatabaseRW, I mean it already has all the changes
  
  [2017-03-06T21:41:36Z] samratdebroy: Yeah that works for me, if Gab's also good with this then go for it
  
  [2017-03-06T21:44:20Z] senagav: okay its gone
  
  [2017-03-06T21:45:11Z] gab: Oh wow WebStorm doesn't make the difference between the two x)
  
  [2017-03-07T02:19:43Z] samratdebroy: Is anyone working on backend right now? Don't wanna duplicate work for nothing. Otherwise, am I free to do what I want?
  
  [2017-03-07T02:20:48Z] senagav: I did work on it earlier, I just created an action for deleting and was looking into it but I stopped that, studying for midterm
  
  [2017-03-07T02:26:40Z] samratdebroy: okay sounds, good. in that case i'm going to look into either pushing the timetable to Firebase or adding error checks
  
  [2017-03-07T02:35:10Z] gab: Do we want the subscribers to be an array?
  
  [2017-03-07T02:37:59Z] samratdebroy: No I think under the subscriber object just have a list of UIDs as keys
  
  [2017-03-07T02:38:09Z] samratdebroy: the values can simply be their display name
  
  [2017-03-07T02:38:22Z] samratdebroy: or anything for that matter, the values would be arbitrary
  
  [2017-03-07T02:39:41Z] gab: Firebase won't add them if they're empty tho
  
  [2017-03-07T02:39:50Z] gab: So I put like a "1" inside?
  
  [2017-03-07T02:39:52Z] samratdebroy: exactly, so might as well add the diaplay name
  
  [2017-03-07T02:39:59Z] gab: Ok
  
  [2017-03-07T02:40:15Z] samratdebroy: since you already have access to the user, it shouldn't add any complexity
  
  [2017-03-07T02:48:38Z] gab: Three little lines but I understand everything better
  
  [2017-03-07T02:49:01Z] gab: Next is removing courses which would be very useful for testing
  
  [2017-03-07T02:52:17Z] samratdebroy: Nice, just saw your code. Simple and clean. I'm thinking that it would maybe be useful to take screenshots when we complete subtasks and comment them on Github. Or at least make a comment each time you check a subtask as completed
  
  [2017-03-07T02:52:54Z] samratdebroy: As for the removing part, Senega is going to be implementing it next sprint. For now you can just manually remove nodes from the database directly
  
  [2017-03-07T02:53:09Z] gab: Yeah that's what I've been doing but it's annoying
  
  [2017-03-07T02:53:38Z] samratdebroy: Why do you need to remove courses now?
  
  [2017-03-07T02:54:00Z] samratdebroy: ohhh because your thing only works once per section
  
  [2017-03-07T02:54:01Z] samratdebroy: nvm
  
  [2017-03-07T02:54:09Z] samratdebroy: oh damn
  
  [2017-03-07T02:54:16Z] gab: ?
  
  [2017-03-07T02:55:08Z] samratdebroy: makes me realize that whenever we switch sections, we are still following the same course, but we don't unsubscribe from the previous sections
  
  [2017-03-07T02:55:42Z] gab: That's gonna be part of the "removing" part
  
  [2017-03-07T02:55:51Z] gab: It's basically the same action
  
  [2017-03-07T02:55:53Z] samratdebroy: Because in my head, you only had to care about unsubscribing when you removed a course from the course array, but when you change sections, you overwrite course array without actually removing any node
  
  [2017-03-07T02:56:08Z] gab: Just call the remove function and then the add function
  
  [2017-03-07T02:56:17Z] gab: Basically do the switch for them
  
  [2017-03-07T02:56:46Z] samratdebroy: yup, we'll need to remember that next sprint. To remove the subscribers even when just making a switch of sections.
  
  [2017-03-07T02:57:08Z] gab: Eehhh... new issue or can we add it as a task?
  
  [2017-03-07T02:57:15Z] samratdebroy: subtask?
  
  [2017-03-07T02:57:33Z] samratdebroy: If we make a function out of that, then it's literally adding three lines in the code.
  
  [2017-03-07T02:58:02Z] gab: Can we modify issue 81 to say "and switch sections"
  
  [2017-03-07T02:58:10Z] samratdebroy: maybe we can just comment this fact without making a separate subtask
  
  [2017-03-07T02:58:18Z] samratdebroy: or yeah just modify the subtask's name
  
  [2017-03-07T02:58:47Z] gab: Where? Technically it's part of adding AND removing
  
  [2017-03-07T02:58:57Z] gab: I'm gonna put it in remove
  
  [2017-03-07T02:59:45Z] samratdebroy: in "remove subscriber" subtask
  
  [2017-03-07T03:00:31Z] gab: But it's also part of adding tho
  
  [2017-03-07T03:00:54Z] samratdebroy: true.. but if we add it to adding, then we're adding it to this sprint
  
  [2017-03-07T03:01:01Z] gab: I'll create a subtask named "Switching sections should remove the course from the course array and add the new one"
  
  [2017-03-07T03:01:11Z] samratdebroy: a good enough
  
  [2017-03-07T03:01:13Z] gab: A subtask in issue81
  
  [2017-03-07T03:12:45Z] samratdebroy: <@U3UG2TZB2> small problem with your code, If its a lab section, it doesn't append the '1' for the first lab node
  
  [2017-03-07T03:13:30Z] samratdebroy: because the path to lab sections is courseNumber + section.section + 1
  
  [2017-03-07T03:13:40Z] samratdebroy: (well to the first one at least)
  
  [2017-03-07T06:44:53Z] samratdebroy: <@U3UG2TZB2> <@U3UP6A3GV>  I've basically encountered a problem that I simply don't know how to resolve. It would be appreciated if you could look into it. Basically, I'm trying to push the timetable objects I created into Firebase. I've tried the update() and set() methods, but neither seem to work. I created another object that's structured exactly like my timetable, but somehow that one seems to pass. I legit am out of hope and ideas. plz help
  
  [2017-03-07T06:47:09Z] samratdebroy: <@U3VTHE5U6|samratdebroy> uploaded a file: <https://soen-341team.slack.com/files/samratdebroy/F4DUC2H33/pasted_image_at_2017_03_07_01_45_am.png|WorkingTimetablevsNonWorking> and commented: "Timetable" is a fake timetable that I manually created while Timetable2 is the real object created from the rest of our code. As you can see, both objects have the exact same structure, yet only the first one manages to get to Firebase :disappointed:
  
  [2017-03-07T06:48:29Z] samratdebroy: I put my code in a new branch called "pushTimetableToFirebase" and the critical code is between lines 160 and 190 of firebase.js
  
  [2017-03-07T13:39:50Z] senagav: I have a midterm today, after I do that I will take a look!
  
  [2017-03-07T20:26:12Z] gab: I looked at it. Very strange. Is it because the second object is too big?
  
  [2017-03-07T20:53:56Z] gab: Welp I tried to do set and it deleted the coen346Y section
  
  [2017-03-07T20:54:03Z] gab: so I'll fix that
  
  [2017-03-08T01:46:04Z] samratdebroy: Trying to get to the root of the problem, found this after taking a heap snapshot (in inspector, select the ''Profiles'' tab and take a snapshot)
  
  [2017-03-08T01:46:32Z] samratdebroy: <@U3VTHE5U6|samratdebroy> uploaded a file: <https://soen-341team.slack.com/files/samratdebroy/F4F3LQ2CT/pasted_image_at_2017_03_07_08_46_pm.png|Random strings from Heap Snapshot, trying to push timetable>
  
  [2017-03-08T01:46:45Z] samratdebroy: first three or so lines are interesting
  
  [2017-03-08T01:47:05Z] samratdebroy: Somehow, despite looking exactly the same in the console, i'm guessing the two timetables are different
  
  [2017-03-08T01:52:50Z] gab: What does the rest of the second line say
  
  [2017-03-08T01:53:00Z] samratdebroy: I can't read it...
  
  [2017-03-08T01:54:56Z] gab: Hmm how did you print it?
  
  [2017-03-08T02:04:53Z] samratdebroy: basically, you first load up the page and before clicking anything you press on take Heap screenshot under the profiles tab of the inspector
  
  [2017-03-08T02:05:33Z] samratdebroy: then you add a course and choose a section. Afterwareds, you take another heap screenshot
  
  [2017-03-08T02:06:22Z] samratdebroy: then you'll see a drop down box on the left of the "class filter" text box which should say "Summary"
  
  [2017-03-08T02:06:39Z] samratdebroy: You change that to "Comparison" and then press on the first string you see
  
  [2017-03-08T02:07:49Z] gab: I don't see the same thing
  
  [2017-03-08T02:07:54Z] gab: Are you on chrome?
  
  [2017-03-08T02:07:58Z] samratdebroy: yes
  
  [2017-03-08T02:08:50Z] gab: Ok got it
  
  [2017-03-08T02:09:45Z] gab: It only says "if you really do want to only update some of the children"
  
  [2017-03-08T02:10:37Z] gab: So we need to use an object with integer keys?
  
  [2017-03-08T02:10:46Z] gab: So like 0,1,2,3,etc. and then put the uid inside?
  
  [2017-03-08T02:10:49Z] samratdebroy: No that's IF you wanted to pass an Array
  
  [2017-03-08T02:11:02Z] samratdebroy: but the thing is that we're NOT supposed to have an array, so something is up
  
  [2017-03-08T02:11:17Z] samratdebroy: We're supposed to have an object
  
  [2017-03-08T02:11:28Z] gab: Maybe it sees theres multiple objects and makes an array
  
  [2017-03-08T02:11:30Z] samratdebroy: Maybe the date keys are being treated as numbers?
  
  [2017-03-08T02:11:37Z] gab: Maybe
  
  [2017-03-08T02:11:58Z] gab: What if you do .toString() before putting them in the timetable?
  
  [2017-03-08T02:12:12Z] gab: Hmm actually I don't think it'll change anything
  
  [2017-03-08T02:13:57Z] samratdebroy: oh yeah I already tried that..
  
  [2017-03-08T02:14:06Z] samratdebroy: for the dates right?
  
  [2017-03-08T03:39:25Z] senagav: if you hover over the message the full message shows
  
  [2017-03-08T03:40:45Z] samratdebroy: I think the error might stem from the fact that timetable gets its values from a promise, but instead of waiting for the promise to resolve, we just update timetable and return it. This means we return timetable before it gets any values... maybe. I put a breakpoint at line 185 where Timtable2 gets updated with the timetable object and that object its empty (even though in the console.log it's not)
  
  [2017-03-08T03:41:08Z] samratdebroy: I'm guessing when we output to the console, we resolve the promise or something
  
  [2017-03-08T03:41:42Z] samratdebroy: basically, synchronization problems
  
  [2017-03-08T05:04:13Z] samratdebroy: OIHHHHHHHHHHHHHHHH MYYYYYYYYYYYYY GOOOOOOOODDDDDDDDDDDDD ITTTTTTTT WORKSSSSSSSSS THANK GOD LORD WOW YESSSSSSS
  
  [2017-03-08T22:09:22Z] gab: So you would think that using the already integrated Google Sign In in firebase would make it easier to implement the calendar API
  
  [2017-03-08T22:09:32Z] gab: Nope. I need to redo the whole sign in flow.
  
  [2017-03-08T22:10:25Z] samratdebroy: What exactly do you mean?
  
  [2017-03-08T22:10:52Z] gab: It won't let you access the user token or gapi client
  
  [2017-03-08T22:11:06Z] gab: I mean technically I just need the gapi
  
  [2017-03-08T22:11:50Z] samratdebroy: wait, so we can't access the gapi even though we log in with google ?!?
  
  [2017-03-08T22:11:57Z] gab: Exactly
  
  [2017-03-08T22:12:03Z] samratdebroy: What type of change would we need to make?
  
  [2017-03-08T22:12:33Z] gab: Instead of letting Firebase handle the sign in, we do it ourselves and then use the token to sign in in Firebase and then Google Calendar
  
  [2017-03-08T22:13:03Z] gab: There is a function that lets you authenticate in Firebase with an oauth token
  
  [2017-03-08T22:14:28Z] samratdebroy: Do you think it's going to be a huge change? connecting to google calendar is for next sprint anyway so there's no rush rn
  
  [2017-03-08T22:14:43Z] gab: I don't know yet
  
  [2017-03-08T22:44:02Z] gab: It's weird because they say if we want additional scopes, we can add them: <https://firebase.google.com/docs/auth/web/google-signin>
  
  [2017-03-08T22:44:24Z] gab: Why would we be able to do that if we can't access the calendar for example
  
  [2017-03-08T23:14:57Z] samratdebroy: Did you have a look at this?
  
  [2017-03-08T23:15:24Z] gab: Yes but this was in 2015, they have remade their SDK since then so I'm not sure if I should trust it
  
  [2017-03-08T23:15:34Z] samratdebroy: ohhh kk, good point
  
  [2017-03-08T23:16:12Z] gab: I'm following this: <https://firebase.google.com/docs/auth/web/google-signin>
  
  [2017-03-08T23:16:19Z] gab: For some reason result.credential is undefined
  
  [2017-03-08T23:20:46Z] gab: It's during those times I really like strong typed languages
  
  [2017-03-08T23:21:10Z] gab: Credential is there so I'm guessing it's a synchronization issue?
  
  [2017-03-08T23:21:15Z] samratdebroy: so in our "loginWithProvider" function, currentUser doesn't contain a .credentials field?
  
  [2017-03-08T23:21:41Z] gab: I've put currentUser = result.user and it is still working...
  
  [2017-03-08T23:21:46Z] gab: It's like it's selecting what it needs
  
  [2017-03-08T23:22:35Z] gab: and currentUser is defined by something else in our program so no it does not contain .credentials
  
  [2017-03-08T23:23:00Z] gab: I've got an idea
  
  [2017-03-08T23:28:10Z] samratdebroy: I couldn't do anything
  
  [2017-03-08T23:28:15Z] samratdebroy: Are you making progress?
  
  [2017-03-08T23:28:51Z] gab: They have variables name "a" kinda makes it hard
  
  [2017-03-08T23:29:24Z] samratdebroy: do you know what's happening here .then(firebaseAuth.currentUser) ?
  
  [2017-03-08T23:29:37Z] samratdebroy: is currentUser s function?
  
  [2017-03-08T23:29:40Z] gab: I think it's just putting the result in firebaseAuth.currentUser?
  
  [2017-03-08T23:29:48Z] gab: Like the resolution of the promise
  
  [2017-03-08T23:30:28Z] samratdebroy: ohhhh I don't think it's putting anything INSIDE current user, I think it just RETURNS the current user
  
  [2017-03-08T23:31:09Z] samratdebroy: So maybe we could do what they do in the link you sent and just make sure to return currentUser ?\
  
  [2017-03-08T23:32:06Z] gab: What do you mean return currentUser?
  
  [2017-03-08T23:33:01Z] samratdebroy: oh wait nvm, it's not even returning currentUser, but the function as a whole IS returning something.
  
  [2017-03-08T23:36:19Z] samratdebroy: it wouldn't make sense to say that currentUser is being given any data would it? the .then() function only serves to call functions no?
  
  [2017-03-08T23:37:09Z] gab: Yeah it's a callback
  
  [2017-03-08T23:41:55Z] gab: So it seems it is setting it to something somehow
  
  [2017-03-08T23:43:06Z] samratdebroy: hmm okay
  
  [2017-03-08T23:43:21Z] samratdebroy: well now you have everything you need for the google calendar stuff right?
  
  [2017-03-08T23:43:42Z] gab: No I need the access token
  
  [2017-03-08T23:43:58Z] samratdebroy: oh it's not inside result?
  
  [2017-03-08T23:44:00Z] gab: It doesn't actually save the result, it only selects what is defined in currentUser
  
  [2017-03-08T23:45:32Z] gab: I managed to make currentUser.accessToken go from null to undefined so there`s that
  
  [2017-03-08T23:46:17Z] samratdebroy: check if there's a user.providerData inside currentUser
  
  [2017-03-08T23:47:23Z] gab: <@U3UG2TZB2|gab> uploaded a file: <https://soen-341team.slack.com/files/gab/F4F27BBUZ/pasted_image_at_2017_03_08_06_47_pm.png|Pasted image at 2017-03-08, 6:47 PM> and commented: The accessToken is me messing around. It shouldn't be there
  
  [2017-03-08T23:47:33Z] gab: That is what it saves
  
  [2017-03-08T23:48:16Z] samratdebroy: huh there's really not much to it then..
  
  [2017-03-08T23:55:11Z] samratdebroy: welp, I can't really seem to understand this either. I'm gonna start studying for ENGR290 now, so i'm giving up for today. sorry man
  
  [2017-03-08T23:55:19Z] gab: Same
  
  [2017-03-09T15:26:25Z] gab: I thought about it. It would be easier to create an intermediate object that we control and store the accessToken in it instead of hacking it into the Firebase user
  
  [2017-03-09T15:26:51Z] gab: It would have to be some sort of prop that would be synchronized with currentUser because if the user changes, the token changes
  
  [2017-03-09T15:46:09Z] samratdebroy: I agree, but we're gonna have to be very very careful with it and be absolutely sure that the information doesn't leak between users. We'll need to have a bunch of security checks each time the data is used.
  
  [2017-03-10T14:26:39Z] gab: <@U3UG2TZB2|gab> uploaded a file: <https://soen-341team.slack.com/files/gab/F4GJL489Y/pasted_image_at_2017_03_10_09_25_am.png|Pasted image at 2017-03-10, 9:25 AM> and commented: Ok after looking through the new documentation, it seems we can access the accessToken here. This is in login.jsx. Just have to figure out how to access the API with that accessToken.
  
  [2017-03-10T14:27:09Z] gab: <@U3UG2TZB2|gab> uploaded a file: <https://soen-341team.slack.com/files/gab/F4GKQ0FGC/pasted_image_at_2017_03_10_09_26_am.png|Pasted image at 2017-03-10, 9:26 AM> and commented: I also get this everytime I log out. Does anyone else see it?
  
  [2017-03-10T16:49:24Z] senagav: I get the same
  
  [2017-03-14T14:31:47Z] samratdebroy: sidenote: Maybe in the future we'll need to use the Firebase transaction-system for managing read/writes related to our courseArray (especially when we delete a course and rearrange the order of the array). This might not actually be necessary since actual concurrency problems are unlikely to happen, but just a thought.
  
  [2017-03-14T14:36:44Z] samratdebroy: <@U3VTHE5U6|samratdebroy> uploaded a file: <https://soen-341team.slack.com/files/samratdebroy/F4J3QA1QA/pasted_image_at_2017_03_14_10_36_am.png|Firebase Transactions>
  
  [2017-03-15T17:24:16Z] gab: Using Nodejs for the Google API won't work in a browser
  
  [2017-03-15T17:29:07Z] samratdebroy: Do we have any alternatives or are we at a dead end right now
  
  [2017-03-15T17:29:36Z] gab: Gonna have to use Javascript but I'm looking at npm modules that could help us
  
  [2017-03-15T17:29:55Z] senagav: <https://github.com/google/google-api-nodejs-client> is this helpful?
  
  [2017-03-15T17:30:20Z] samratdebroy: Ok ok sounds good
  
  [2017-03-15T17:30:38Z] gab: Thing is for Nodejs you need a bunch of modules that are local stuff like fs
  
  [2017-03-15T17:30:50Z] gab: You can't require fs from a browser it makes no sense
  
  [2017-03-15T17:31:17Z] samratdebroy: Oh so like plug ins that users would need on their computers?
  
  [2017-03-15T17:31:27Z] gab: Yeah I tested it locally on my machine and it works fine
  
  [2017-03-15T17:31:43Z] gab: You need a client_secret.json next to your .js file
  
  [2017-03-15T17:31:49Z] gab: That's why you need a filestream
  
  [2017-03-15T17:32:20Z] samratdebroy: Hmm okay
  
  [2017-03-15T17:32:40Z] samratdebroy: I haven't really looked into it much so I can't really give much feedback.
  
  [2017-03-15T17:32:56Z] samratdebroy: But we're sure that chrome doesn't natively support that?
  
  [2017-03-15T17:33:22Z] samratdebroy: Honestly the last time i had to download plug ins for anything is like flash back a couple of years
  
  [2017-03-15T17:33:53Z] samratdebroy: I don't really remember encountering any websites recently that required the user to download additional stuff to use the website
  
  [2017-03-15T17:34:53Z] samratdebroy: So is it possible that some/most browsers would have these modules included?
  
  [2017-03-15T17:35:26Z] gab: Webpack doesn't let me compile so...
  
  [2017-03-15T17:36:07Z] samratdebroy: Oh.. Well i barely understand javascript at this point so idk what youd need for node.js module to work with webpack
  
  [2017-03-15T17:36:21Z] gab: The fs module is meant to create a filestream like in Java where you specify a path
  
  [2017-03-15T17:36:34Z] samratdebroy: Gonna need to call for backup. <@U3UP6A3GV>  any idea?
  
  [2017-03-15T17:36:53Z] samratdebroy: Right
  
  [2017-03-15T17:37:13Z] samratdebroy: So is this basically cookies?
  
  [2017-03-15T17:37:26Z] gab: Don't think I've heard of a browser that has permission to do that
  
  [2017-03-15T17:37:36Z] samratdebroy: Caching data in the user's local storage
  
  [2017-03-15T17:37:36Z] gab: It's not meant for browsers, so it's not cookies
  
  [2017-03-15T17:37:41Z] samratdebroy: Ohh
  
  [2017-03-15T17:38:14Z] gab: Otherwise you could have code in your react app that just transfers the files from a user's desktop to your server
  
  [2017-03-15T17:38:19Z] gab: Not good
  
  [2017-03-15T17:39:34Z] samratdebroy: I seee
  
  [2017-03-15T17:39:38Z] samratdebroy: Hmm
  
  [2017-03-15T17:39:49Z] samratdebroy: But why would we need that with OAuth?
  
  [2017-03-15T17:40:26Z] gab: <https://developers.google.com/google-apps/calendar/quickstart/nodejs>
  
  [2017-03-15T17:40:29Z] gab: Look at step 1
  
  [2017-03-15T17:44:22Z] samratdebroy: Hmm i see the issue. I'll look into it and let you know if i find anything
  