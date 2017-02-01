SLACK GROUP CONVERSATION
Start Date: January 23rd, End Date: February 2nd 
*   [2017-01-23T21:52:05Z] mukulika.dey: Hi guys! Can you send me your usernames for github account so I can add you as collaborators to the repository? 
* [2017-01-23T21:52:46Z] jonathan: j-suguma 
*   [2017-01-24T00:08:33Z] gab: snoscope
*   [2017-01-24T02:30:56Z] coreylevine: GitHub username: coreylevine
*   [2017-01-24T02:33:11Z] mukulika.dey: Okay done! :) 
*   [2017-01-25T16:58:29Z] mukulika.dey: Guys reminder meeting at 1:45 PM - I'll let you guys know where as soon as I find a place 
*   [2017-01-25T18:22:07Z] mukulika.dey: Guys come to room 937-1
*  [2017-01-25T18:22:30Z] jonathan: Across the vending machines when u come up from the escalators! 
*   [2017-01-25T19:58:00Z] mukulika.dey: set up a reminder “database logistics” in this channel at 6pm Sunday, January 29th, Eastern Standard Time.
*   [2017-01-25T19:59:16Z] mukulika.dey: set up a reminder “database logistics” in this channel at 7pm Saturday, January 28th, Eastern Standard Time.
*   [2017-01-26T05:07:49Z] mukulika.dey: Link to google doc: Friday's Tutorial - Presenting the requirements = <https://docs.google.com/document/d/11Q8yR22GWTMAk5KriSkcIO6dPURVNv3gl_DzZCFuECI/edit?usp=sharing>
*   [2017-01-26T05:10:31Z] mukulika.dey: Feel free to make any modifications to the document. Thanks!
*   [2017-01-27T17:09:34Z] mukulika.dey: 273874 - tutorial room code 
*   [2017-01-27T17:09:47Z] mukulika.dey: <@U3TTSUCPK|mukulika.dey> pinned a message to this channel. 
*  [2017-01-27T17:53:28Z] mukulika.dey: React JS, HTML/CSS, Your preferred choice of IDE, Google API, Calander API, Firebase for JS 
*     [2017-01-27T17:54:56Z] senagav: <https://m.youtube.com/watch?list=PL6gx4Cwl9DGBbSLZjvleMwldX8jGgXV6a&amp;v=DiLVAXlVYR0>
*     React JS / Redux Tutorial  - 1 - What is Redux?
*     https://m.youtube.com/watch?&amp;v=DiLVAXlVYR0
*   [2017-01-27T17:55:17Z] mukulika.dey: ReactFire 
*   

*   [2017-01-27T17:58:59Z] samratdebroy: <https://www.firebase.com/docs/web/libraries/>
*     JavaScript Libraries - Firebase
*     https://www.firebase.com/docs/web/libraries/
*   [2017-01-27T22:08:22Z] gab: <http://babeljs.io/>
*     Babel · The compiler for writing next generation JavaScript
*     http://babeljs.io/
*   [2017-01-27T22:08:34Z] gab: To be able to write JSX with React
*   [2017-01-27T23:16:03Z] gab: <https://github.com/firebase/reactfire> There's our setup environment
*     firebase/reactfire
*     https://github.com/firebase/reactfire
*   [2017-01-27T23:28:46Z] regina.kandiah: Thanks!
*   [2017-01-27T23:30:44Z] gab: I don't know if we need Redux tho... We can always add it to this
*   [2017-01-27T23:32:27Z] jonathan: so use reactfire instead?
*   [2017-01-27T23:32:47Z] senagav: reactfire is for the database
*   [2017-01-27T23:32:47Z] gab: I just read, I think this is only the bridge between Firebase and React. You still need to install React
*   [2017-01-27T23:33:54Z] gab: If we're super lazy we can use <http://mern.io/> but its MongoDB instead of Firebase
*     MERN v2.0 - Build production ready universal apps easily
*     http://mern.io/
*   [2017-01-27T23:39:49Z] gab: Here's a boilerplate that has basically everything we need <https://github.com/btomashvili/react-redux-firebase-boilerplate>
*     btomashvili/react-redux-firebase-boilerplate
*     https://github.com/btomashvili/react-redux-firebase-boilerplate
*   [2017-01-28T00:40:39Z] gab: Hey I got it working
*   [2017-01-28T00:41:01Z] gab: <@U3UG2TZB2|gab> uploaded a file: <https://soen-341team.slack.com/files/gab/F3YCNSS3H/pasted_image_at_2017_01_27_07_40_pm.png|Pasted image at 2017-01-27, 7:40 PM>
*   [2017-01-28T00:41:09Z] gab: I signed in from the boilerplate website
*   [2017-01-28T00:41:40Z] senagav: I got it working too
*   [2017-01-28T00:41:49Z] senagav: I have it on a branch
*   [2017-01-28T00:42:50Z] jonathan: you guys got firebase working?
*   [2017-01-28T00:42:56Z] gab: I'm guessing we should have someone responsible for the DB as it is tied to a Google account
*   [2017-01-28T00:42:57Z] gab: yeah
*   [2017-01-28T00:43:28Z] jonathan: okie ill make a task for it and someone can put it as complete once its merged onto the master and what not
*   [2017-01-28T00:43:40Z] gab: allright
*   [2017-01-28T00:43:59Z] coreylevine: Should we make a new google account just for this project
*   [2017-01-28T00:44:06Z] coreylevine: That way we can all have access to it
*   [2017-01-28T00:44:59Z] gab: Yeah I think we're gonna have to do that
*   [2017-01-28T00:45:30Z] coreylevine: Alright, I'll make that when I get home
*   [2017-01-28T00:48:04Z] gab: What confuses me is that there is basically no HTML, it's all generated
*   [2017-01-28T00:55:51Z] senagav: In the index.html folder theres a class called react-root
*   [2017-01-28T00:56:25Z] senagav: and in your index.jsx you specify that you want your app to be displayed in the container with the class react-root
*   [2017-01-28T00:56:59Z] senagav: and each container has basic html that it has to render
*   [2017-01-28T00:57:42Z] senagav: So just go through the components and look at the render method and you'll see that theres html that is being rendered
*   [2017-01-28T00:57:49Z] senagav: I hope that helps a little
*   [2017-01-28T00:58:02Z] jonathan: yaaa watching the new boston videos and its basically that :stuck_out_tongue:
*   [2017-01-28T00:59:05Z] coreylevine: Can you post the link to those videos pleaseeee
*   [2017-01-28T00:59:07Z] gab: Oh I see
*   [2017-01-28T00:59:17Z] jonathan: senaga put it, its above
*   [2017-01-28T00:59:36Z] coreylevine: Oh okk, I'm gonna watch them tonight 
*   [2017-01-28T02:05:47Z] coreylevine: Gmail account:
*   [2017-01-28T02:06:04Z] coreylevine: Email: <mailto:soen341team1@gmail.com|soen341team1@gmail.com>
*   [2017-01-28T02:06:17Z] coreylevine: Password: scrumleader
*   [2017-01-28T20:10:03Z] gab: Mukulika, could you connect your github account here <https://soen-341team.slack.com/apps/A0F7YS2SX-github> and enable notifications in the github channel for the repo?
*     GitHub
*     https://soen-341team.slack.com/apps/A0F7YS2SX-github
*   [2017-01-29T00:00:00Z] slackbot: Reminder: database logistics.
*  [2017-01-29T01:46:57Z] mukulika.dey: added an integration to this channel: <https://soen-341team.slack.com/services/B3XV8F4J1|github>
*   [2017-01-31T01:33:02Z] mukulika.dey: Guys a reminder: team meeting tomorrow at 11:45 am . I will let you know the location soon. 
*   [2017-01-31T01:33:58Z] regina.kandiah: Sounds good
*   [2017-01-31T01:49:46Z] gab: :+1:
*   [2017-01-31T01:59:56Z] senagav: :+1::skin-tone-4:
*   [2017-01-31T02:00:30Z] brojam: Sounds good!
*   [2017-01-31T02:00:34Z] jonathan: :white_check_mark: 
*   [2017-01-31T12:55:26Z] regina.kandiah: Fyi we should have everything done by Wednesday not Friday 
*   [2017-01-31T12:55:32Z] regina.kandiah: For sprint one
*   [2017-01-31T12:56:57Z] coreylevine: Yeah, I agree
*   [2017-01-31T13:32:48Z] brojam: Not should, must. The TA is only evaluating based on what we submit by Wednesday; he sent an email saying this.
*   [2017-01-31T13:33:58Z] jonathan: Yupp and there is quite a bit 
*   [2017-01-31T14:09:48Z] gab: We should assign roles today during the meeting
*   [2017-01-31T14:15:51Z] senagav: We need to break down whats already done in environmentTest and then do pull requests to merge in master, ill do a pull request with just the environment set up with my test database i had before someone merge it and then Gabriel do a pull request with the real database
*   [2017-01-31T14:16:01Z] senagav: The rest we can figure out during the meeting
*   [2017-01-31T14:16:53Z] mukulika.dey: Okay that sounds good. 
*   [2017-01-31T14:17:51Z] mukulika.dey: I'm on my way to school now, I can merge it once you do your pull request 
*   [2017-01-31T14:18:54Z] gab: Can't we do one pull request for the whole environmentTest branch and merge it?
*   [2017-01-31T14:19:13Z] senagav: idk i just thought it would look better if we had more commits :stuck_out_tongue:
*   [2017-01-31T14:19:37Z] senagav: but sure I could do one pull request if you want
*   [2017-01-31T14:20:02Z] gab: Your repo is what which commit?
*   [2017-01-31T14:20:07Z] gab: is at which commit*
*   [2017-01-31T14:20:19Z] senagav: i have latest changes
*   [2017-01-31T14:20:34Z] gab: Yeah so it's simpler to just merge it once
*   [2017-01-31T14:20:37Z] gab: I think
*   [2017-01-31T14:20:47Z] senagav: okay sure doing that right now
*   [2017-01-31T14:23:15Z] jonathan: Make sure to put reviewers or wtv!
*   [2017-01-31T14:44:43Z] gab: I gave the pull request a thumbs up so that other people can have a look at it too before we merge it
*   [2017-01-31T14:50:15Z] regina.kandiah: Alright I'm gonna look into it
*   [2017-01-31T15:00:54Z] regina.kandiah: Btw do you think we should remove the options of logging in with fb/twitter from the ui since we don't need it and it's disabled
*   [2017-01-31T15:01:20Z] mukulika.dey: Guys 6th floor empty bench/table in the back 
*   [2017-01-31T15:01:32Z] regina.kandiah: Okie
*   [2017-01-31T15:29:09Z] mukulika.dey: Guys my bad! 
*   [2017-01-31T15:29:15Z] mukulika.dey: I meant Hall 6th floor 
*   [2017-01-31T15:29:34Z] gab: Yes we should remove it
*   [2017-01-31T15:36:16Z] jonathan: <@U3UUSE25S|jonathan> pinned a message to this channel.
*   [2017-01-31T15:37:02Z] samratdebroy: <@U3VTHE5U6|samratdebroy> pinned a message to this channel.
*     React JS / Redux Tutorial  - 1 - What is Redux?
*     https://m.youtube.com/watch?&amp;v=DiLVAXlVYR0
*   [2017-01-31T18:15:51Z] gab: Mukulika you should make the master branch protected so that people don't accidentaly push to it
*   [2017-01-31T18:47:43Z] mukulika.dey: Alright done. 
*   [2017-01-31T20:56:43Z] gab: If you could reference issues in your commit message that would be appreciated. I think we are evaluated on that.
*   [2017-01-31T20:56:55Z] gab: Just add # and the id of the issue in your commit message
*   [2017-01-31T22:06:27Z] jonathan: <@U3UUSE25S|jonathan> pinned a message to this channel.
*   [2017-01-31T23:52:18Z] coreylevine: Sorry if there are a lot of changes made to github just now, <@U3U0MS933> and I were trying some things out.
*   [2017-01-31T23:53:11Z] coreylevine: In the end we just merged the branch that Senaga made and Regina changed a bit of text in the homepage so that her name shows up under contributors on github
*   [2017-01-31T23:53:53Z] gab: Once we remove the Home button, should we make the title button redirect to the schedule generator if the user is logged in?
*   [2017-01-31T23:54:21Z] coreylevine: Yeah, that would be convenient
*   [2017-01-31T23:54:49Z] jonathan: Also someone can now close the issue concerning the stuff that was completed with the beach thar senaga made that you guys just merged 
*   [2017-01-31T23:54:59Z] coreylevine: Ill close it now
*   [2017-01-31T23:58:23Z] coreylevine: Should I close issue #13?
*   [2017-01-31T23:58:42Z] coreylevine: "As a user, I should be able to login to the website"
*   [2017-01-31T23:58:50Z] gab: Yes
*   [2017-01-31T23:59:05Z] coreylevine: Alright, so now everything is done for sprint 1
*   [2017-01-31T23:59:18Z] jonathan: Yaaaay gj everyone :+1: :+1: 
*   [2017-01-31T23:59:33Z] gab: Guys don't forget to reference the issue when you push a commit that fixes it
*   [2017-01-31T23:59:38Z] gab: <https://github.com/mukulikadey/SOEN341-Group1/issues/15>
*     Remove Twitter, Facebook and Github login/register buttons. · Issue #15 · mukulikadey/SOEN341-Group1 · GitHub
*     https://github.com/mukulikadey/SOEN341-Group1/issues/15
*   [2017-01-31T23:59:46Z] gab: Here it says I did a commit that referenced the issue
*   [2017-02-01T00:00:03Z] gab: That way it's easier to track how it was fixed
*   [2017-02-01T00:00:36Z] senagav: How do you reference it?
*   [2017-02-01T00:00:50Z] gab: Put # and the ID of the issue
*   [2017-02-01T00:01:07Z] jonathan: Like #19 for issue 19 to be referenced
*   [2017-02-01T00:01:19Z] gab: Like my commit message was literally "#15,#16 Removing useless blablabla"
*   [2017-02-01T00:01:32Z] senagav: Okay will do
*   [2017-02-01T00:02:23Z] coreylevine: So when you commit it should be like this?
*  $git commit -m '#reference message'
*   [2017-02-01T00:02:48Z] gab: Yup
*   [2017-02-01T00:02:55Z] jonathan: <@U3UUSE25S|jonathan> pinned a message to this channel.
*   [2017-02-01T00:03:02Z] coreylevine: Alright, I'll do that from now on
*   [2017-02-01T00:03:12Z] regina.kandiah: Alright sounds good!
*   [2017-02-01T00:06:09Z] coreylevine: Are we only able to login with our google account?
*   [2017-02-01T00:06:41Z] gab: You can create an account with an email
*   [2017-02-01T00:11:28Z] coreylevine: If I initially logged in with the google login button, should I then be able to login with the non-google login?
*   [2017-02-01T00:12:14Z] gab: No to login with google you use the google button
*   [2017-02-01T00:12:31Z] gab: It's faster anyway because the credentials are already in
*   [2017-02-01T00:13:25Z] coreylevine: Should we add that option?
*   [2017-02-01T00:22:52Z] gab: Not sure. On any other website, the form would be used for the local site account.
*   [2017-02-01T00:23:28Z] gab: I think it's clearer that way. What if you have both a local account and a google account
*   [2017-02-01T00:24:11Z] coreylevine: Alright
*   [2017-02-01T00:24:32Z] coreylevine: That makes sense
*   [2017-02-01T00:35:33Z] regina.kandiah: For some reason when I enter the website I don't see the login information on google chrome however I see it on a different browser such as Firefox :/ any ideas why?
*   [2017-02-01T00:36:38Z] coreylevine: Its odd because for everyone else it works on google chrome, right?
*   [2017-02-01T00:37:13Z] coreylevine: We've been trying to fix this for the past 30 minutes already and can't find a solution
*   [2017-02-01T00:55:42Z] gab: What do you mean login information?
*   [2017-02-01T00:57:26Z] gab: Seems to be working fine on my chrome
*   [2017-02-01T00:57:48Z] regina.kandiah: When I go to local host then the first thing I should see is the login page but instead I just see a message that says welcome to home page blah blah
*   [2017-02-01T00:57:55Z] regina.kandiah: But it only seems to be doing on chrome
*   [2017-02-01T00:58:02Z] regina.kandiah: It works fine on Firefox 
*   

*   [2017-02-01T00:58:37Z] regina.kandiah: <@U3U0MS933|regina.kandiah> uploaded a file: <https://soen-341team.slack.com/files/regina.kandiah/F3YEMN480/image_uploaded_from_ios.jpg|That's what I see on chrome>
*   [2017-02-01T00:59:08Z] regina.kandiah: <@U3U0MS933|regina.kandiah> uploaded a file: <https://soen-341team.slack.com/files/regina.kandiah/F3Z8A4DPE/image_uploaded_from_ios.jpg|But this is what we're supposed to see>
*   [2017-02-01T01:00:15Z] gab: When I do localhost:3000 on chrome it redirects me to /login
*   [2017-02-01T01:00:32Z] gab: Do you have the latest changes?
*   [2017-02-01T01:02:44Z] regina.kandiah: Yepppp :/
*   [2017-02-01T01:03:00Z] senagav: Works on my chrome as well
*   [2017-02-01T15:09:04Z] gab: For the frontends : <https://material.io/guidelines/style/color.html#>
*   [2017-02-01T21:00:22Z] regina.kandiah: <https://logomakr.com/>  &lt;--- cool website to make easy peasy logos
*     Free Logo Maker - Create your own logo in minutes!
*     https://logomakr.com/
*   [2017-02-01T21:01:37Z] coreylevine: Should we upload our slack conversation to our github wiki? Obviously we'll remove the dumb stuff we were talking about a few days ago
*   [2017-02-01T21:03:05Z] regina.kandiah: yeah sure
