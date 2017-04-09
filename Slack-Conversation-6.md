Frontend Channel history     
Date: March 20 - April 8, 2017       


  [2017-03-20T16:24:53Z] gab: I just though of something. Do we display sections on the homepage or just the course number?
  
  [2017-03-20T16:28:18Z] mukulika.dey: I thought it would be cleaner with just the course number
  
  [2017-03-20T16:28:32Z] mukulika.dey: but we can display sections too if you want
  
  [2017-03-20T16:29:32Z] gab: Could be a last sprint thing. I'm seeing something like the subscribed sections in a smaller font underneath the course name
  
  [2017-03-22T03:25:33Z] samratdebroy: <@U3UUSE25S> are you going to be making a lot of changes on this branch tonight?
  
  [2017-03-22T03:41:02Z] jonathan: <@U3VTHE5U6> no that was the last thing
  
  [2017-03-22T16:42:39Z] samratdebroy: So front-end question. Is there any reason we would want to show the "change description" textbox to a user if they don't have the rights to change it on firebase?
  
  [2017-03-22T16:43:36Z] samratdebroy: Right now it's shown to everyone, but only users' in the whitelist have their descriptions pushed to Firebase. The other users can set the description locally, but it doesn't have any impact on others.
  
  [2017-03-22T16:44:04Z] samratdebroy: Is it easy to add an if statement to sometimes show the text box vs. not showing it?
  
  [2017-03-22T17:15:08Z] samratdebroy: All that's required is to use the event.canEditDescription to check if the user has permission or not for the textbox. If you guys can manage that, then everything else is done and <@U3VELBUCA>  can fix the syntax issues on the "editDescription" branch and we can merge
  
  [2017-03-22T17:17:01Z] brojam: It would be best not to show it for users who can't modify it
  
  [2017-03-22T17:20:14Z] samratdebroy: do you know how to do that
  
  [2017-03-22T17:20:32Z] samratdebroy: using the condition event.canEditDescription to turn on/off that functionality
  
  [2017-03-22T17:35:23Z] senagav: i think i do, im going to push it to this branch, sam can you test it
  
  [2017-03-22T17:50:52Z] jonathan: nice it works, so i guess <@U3VELBUCA> can now fix syntax issues?
  
  [2017-03-22T17:56:52Z] brojam: Looks good, I'm just gonna try to fix the timeslots issue on the calendar 
  
  [2017-03-22T17:57:08Z] brojam: <@U3VELBUCA> I'll let you know when I'm so e
  
  [2017-03-22T17:57:16Z] brojam: *done
  
  [2017-03-22T17:59:23Z] coreylevine: Sounds good!
  
  [2017-03-22T19:07:39Z] samratdebroy: <@U3UP6A3GV>  i can test it in about an hour. I'm headed to school right now
  
  [2017-03-22T20:06:54Z] samratdebroy: Okay finished testing! It works perfectly :smile:
  
  [2017-03-22T22:45:52Z] brojam: <@U3VELBUCA> <@U3TTSUCPK> all done
  
  [2017-03-22T22:48:26Z] coreylevine: The build passes on Travis!
  
  [2017-03-22T22:49:05Z] brojam: :smile:
  
  [2017-03-26T05:34:44Z] mukulika.dey: Guys for any frontend changes, we should just push our changes to designWebsite branch, so that way we won't have too many branches. Just pull the recent updates before you make your code modifications everytime, so we avoid as many conflicts as possible.
  
  [2017-03-27T04:18:05Z] mukulika.dey: <@U3UUSE25S> <@U3UMCCNDP> Guys I created a transparent box for the notifications near the Add Course Box on the homepage. I also tried adding the cards for the notifications, but I'm having trouble implementing the removal of the cards. I pushed my changes to a new branch "notificationBox" so it doesn't interfere with anything in designBranch. We can push it to designBranch after it is completed.
  
  [2017-03-27T04:19:16Z] mukulika.dey: This is what I'm trying to go for. Can you please have a look at it? Thanks.
  
  [2017-03-27T19:51:35Z] gab: It might be my inner artist talking but I feel like the black nav bar on top is too heavy. What do you think about making it lighter?
  
  [2017-04-01T21:14:21Z] samratdebroy: basically, the command should be
  
  [2017-04-01T21:14:56Z] samratdebroy: git revert --no-commit Dev~3..Dev
  
  [2017-04-01T21:15:37Z] samratdebroy: or git revert 5f2eb94..HEAD
  
  [2017-04-01T21:15:50Z] samratdebroy: followed by a git commit -m 'message'
  
  [2017-04-01T21:16:11Z] samratdebroy: so my computer isn't really working
  
  [2017-04-01T21:16:15Z] jonathan: O.O
  
  [2017-04-01T21:16:45Z] samratdebroy: I have a revert in the process
  
  [2017-04-01T21:16:58Z] samratdebroy: and forgot to complete it before exiting gitbash
  
  [2017-04-01T21:17:05Z] samratdebroy: so i fucked up and doesn't let me try agian
  
  [2017-04-01T21:56:18Z] samratdebroy: sorry for the mess guys, I didn't know how to reverse in one commit due to the merge into dev in the middle of the commits
  
  [2017-04-01T21:56:47Z] jonathan: do those commits now count as yours? xD
  
  [2017-04-01T21:56:54Z] samratdebroy: Lol I guess so hahaha
  
  [2017-04-01T21:56:56Z] jonathan: LOOOOOOOOOOL
  
  [2017-04-01T21:57:05Z] samratdebroy: I mean your's are still there
  
  [2017-04-01T21:57:12Z] samratdebroy: I just have extra commits and lines :stuck_out_tongue:
  
  [2017-04-01T21:57:20Z] jonathan: lmao okie okie
  
  [2017-04-01T21:57:41Z] mukulika.dey: No one touches dev anymore.
  
  [2017-04-01T21:57:48Z] mukulika.dey: Thank You <@U3VTHE5U6> :slightly_smiling_face:
  
  [2017-04-01T21:58:05Z] samratdebroy: np thanks for free commits
  
  [2017-04-01T22:00:44Z] brojam: Lol
  
  [2017-04-02T00:40:52Z] regina.kandiah: Sorry I accidentally closed issue 124 lol
  
  [2017-04-02T00:40:56Z] regina.kandiah: It's open again
  
  [2017-04-02T00:41:02Z] jonathan: thats our life
  
  [2017-04-02T00:41:03Z] jonathan: LOL
  
  [2017-04-02T00:41:09Z] regina.kandiah: Loool
  
  [2017-04-02T00:41:14Z] regina.kandiah: Quick question 
  
  [2017-04-02T00:41:33Z] regina.kandiah: When I click on the logo does it still navigate the user back to the homepage 
  
  [2017-04-02T00:41:44Z] jonathan: when you are logged in yes
  
  [2017-04-02T00:41:48Z] jonathan: but whe your logged out no
  
  [2017-04-02T00:41:51Z] jonathan: its jsut an img
  
  [2017-04-02T00:41:54Z] jonathan: since there is only one page
  
  [2017-04-02T00:42:12Z] regina.kandiah: Awesome
  
  [2017-04-02T00:42:29Z] regina.kandiah: Also on the login page I think the logo can be bigger
  
  [2017-04-02T00:42:48Z] regina.kandiah: It looks pretty small in perspective to everything
  
  [2017-04-02T00:42:52Z] regina.kandiah: Loooool
  
  [2017-04-02T00:43:10Z] brojam: Yes was planning on making it bitger
  
  [2017-04-02T00:43:32Z] regina.kandiah: Awesome
  
  [2017-04-02T00:43:34Z] coreylevine: fiesty <@U3UUSE25S> !!
  
  [2017-04-02T00:43:51Z] jonathan: :joy:
  
  [2017-04-02T00:44:02Z] brojam: Lol
  
  [2017-04-02T00:44:21Z] brojam: It's cause she was picking at everything we did on friday
  
  [2017-04-02T00:44:44Z] regina.kandiah: Yeah true true
  
  [2017-04-02T00:44:48Z] coreylevine: Of course, im not even a bit surprised
  
  [2017-04-02T00:45:17Z] brojam: <@U3UMCCNDP|brojam> uploaded a file: <https://soen-341team.slack.com/files/brojam/F4T68J5EE/image_uploaded_from_ios.jpg|Image uploaded from iOS>
  
  [2017-04-02T00:45:28Z] brojam: <@U3U0MS933> better?
  
  [2017-04-02T00:45:39Z] coreylevine: It looks so good!!
  
  [2017-04-02T00:45:44Z] regina.kandiah: Awesomeee
  
  [2017-04-02T00:46:05Z] coreylevine: Are we still putting the warning that you need to be logged in with a gmail account to export your schedule?
  
  [2017-04-02T00:46:35Z] gab: I love it
  
  [2017-04-02T00:46:42Z] regina.kandiah: Nope I think Jonathan removed it
  
  [2017-04-02T00:46:51Z] jonathan: ya i removed it
  
  [2017-04-02T00:47:07Z] jonathan: since on the schedule page there is the sign in/sign out thing anyway
  
  [2017-04-02T00:47:49Z] coreylevine: But shouldn't we say somewhere that if the user is logged in with an account other than gmail their export won't work?
  
  [2017-04-02T00:48:06Z] coreylevine: Or you think its intuitive?
  
  [2017-04-02T00:50:39Z] senagav: I think we should keep it 
  
  [2017-04-02T00:58:12Z] brojam: Okay we'll figure out a way to re-add and make it fit with the design
  
  [2017-04-02T01:10:07Z] brojam: <@U3UMCCNDP|brojam> uploaded a file: <https://soen-341team.slack.com/files/brojam/F4T7GL4R2/image_uploaded_from_ios.jpg|Image uploaded from iOS>
  
  [2017-04-02T01:10:13Z] brojam: Is this good?
  
  [2017-04-02T01:15:02Z] brojam: Or thos
  
  [2017-04-02T01:15:11Z] brojam: *or this...
  
  [2017-04-02T01:15:16Z] brojam: <@U3UMCCNDP|brojam> uploaded a file: <https://soen-341team.slack.com/files/brojam/F4T8ZLF3P/image_uploaded_from_ios.jpg|Image uploaded from iOS>
  
  [2017-04-02T01:16:16Z] brojam: The font is bigger on the second one
  
  [2017-04-02T01:17:04Z] gab: I prefer the first one
  
  [2017-04-02T01:21:27Z] brojam: Is it the font-size or the wording that u guys prefer from the first? Or both?
  
  [2017-04-02T01:22:05Z] regina.kandiah: I like the wording from the first
  
  [2017-04-02T01:22:18Z] regina.kandiah: And dude I can't even tell the difference in the size lol
  
  [2017-04-02T01:23:17Z] brojam: Guess only people with perfect vision can notice it :smirk:
  
  [2017-04-02T01:24:25Z] brojam: Then I'll stick with the fiest
  
  [2017-04-02T01:24:37Z] brojam: Any other comments with the homepage?
  
  [2017-04-02T01:27:22Z] brojam: We're also adding these icons next to the input fields
  
  [2017-04-02T01:27:26Z] jonathan: *cough* login/registration *cough*
  
  [2017-04-02T04:14:00Z] brojam: Opinions please
  
  [2017-04-02T04:15:17Z] jonathan: I like it. For the schedule page, the background is simple and goes well with the colour scheme of the classes in the schedule. And the yellow logo matches with the elements in the pictures like the lights 
  
  [2017-04-02T04:15:25Z] senagav: Not feeling that colour for the schedule page
  
  [2017-04-02T04:15:57Z] brojam: Find me a pic u like
  
  [2017-04-02T04:16:28Z] senagav: What happened to the layout from friday
  
  [2017-04-02T04:16:50Z] brojam: That wasn't meant to me mean, btw
  
  [2017-04-02T04:17:58Z] senagav: The more i look at it the better it looks
  
  [2017-04-02T04:18:05Z] jonathan: Yaaas
  
  [2017-04-02T04:18:26Z] senagav: Idk i have too many artistic views, my mind is confuzzled 
  
  [2017-04-02T04:18:58Z] brojam: This is fridays
  
  [2017-04-02T04:20:59Z] senagav: I lik that better
  
  [2017-04-02T04:21:24Z] brojam: Actually this is the one from fridat
  
  [2017-04-02T04:22:35Z] brojam: I'm not :100: on either. The first is a bit too dominant and I find the second too boring but maybe that's good. I dunno
  
  [2017-04-02T04:23:28Z] brojam: But also the first is more consistent with the homepage theme and changes less of the text colours and logo
  
  [2017-04-02T04:44:52Z] regina.kandiah: I kind of like having the whole gradient background
  
  [2017-04-02T04:45:01Z] regina.kandiah: but I think red is a bit too much
  
  [2017-04-02T04:49:58Z] brojam: Ps this is the pic of the gradient
  
  [2017-04-02T19:52:38Z] gab: This might be too much to ask, but did you think about animations?
  
  [2017-04-02T19:52:51Z] gab: Btw it looks super good
  
  [2017-04-02T19:52:57Z] jonathan: what kind of animations
  
  [2017-04-02T20:05:12Z] jonathan: but ya guy vote about the profile page xD
  
  [2017-04-02T20:05:34Z] coreylevine: I like them all! I can't choose a favorite
  
  [2017-04-02T20:05:41Z] brojam: Kol
  
  [2017-04-02T20:05:46Z] gab: I prefer the first one but I feel like the width could be smaller no?
  
  [2017-04-02T20:05:58Z] jonathan: of the box?
  
  [2017-04-02T20:06:12Z] gab: Yeah
  
  [2017-04-02T20:06:17Z] brojam: Ya I think that would be better
  
  [2017-04-02T20:06:27Z] brojam: Sorta like the width of the homepage with the course list
  
  [2017-04-02T20:06:40Z] gab: Yeah try that
  
  [2017-04-02T20:07:31Z] brojam: <@U3UUSE25S> width: 50%
  
  [2017-04-02T21:01:21Z] gab: Cooool, you could make it a bit faster tho
  
  [2017-04-03T01:09:13Z] jonathan: ya that background isnt finalized
  
  [2017-04-03T01:09:20Z] jonathan: we just put it there for now
  
  [2017-04-03T01:09:42Z] coreylevine: Okk
  
  [2017-04-03T01:10:10Z] coreylevine: I like the background thooo
  
  [2017-04-03T01:10:44Z] jonathan: xD we were also thinking of changing the color of the icons on the navbar just for the schedule page to help with the visibility
  
  [2017-04-03T01:10:55Z] jonathan: so if we get that done, then it should be good
  
  [2017-04-08T00:39:45Z] gab: Just because I'm a bit out of the loop. Are we currently doing the front end for how the notifications will look?
  
  [2017-04-08T00:40:13Z] jonathan: the look is done
  
  [2017-04-08T00:40:17Z] jonathan: now its jsut the logic
  
  [2017-04-08T00:44:16Z] gab: So pulling the notifications from the node on firebase and updating the info in the notifications?
  
  [2017-04-08T00:49:26Z] senagav: I have tht  im just going to test it and then commit it
  
  [2017-04-08T00:49:53Z] gab: Ok welp what's left to do then
  
  [2017-04-08T00:50:18Z] brojam: <@U3UP6A3GV> can u commit it to FrontendTest please
  
  [2017-04-08T00:52:46Z] brojam: basically FrontendTest was originated from Dev and then we pulled Frontend
  
  [2017-04-08T00:53:07Z] brojam: however FrontendTest is kinda broken right now in the sense that the home page loads forever
  
  [2017-04-08T00:54:03Z] brojam: if anything do all your code and copy paste it in a text file and send it to us so we can jsut copy paste it in FrontendTest so we dont have to deal with mrrge conflicts
  

  
 
  