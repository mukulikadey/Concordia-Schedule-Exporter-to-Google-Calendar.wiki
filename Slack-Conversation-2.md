SLACK GROUP CONVERSATION  
Start Date: February 3, End Date: February 5th    

----- February 3rd, 2017 -----  
gab [4:12 PM] I am updating the issues based on the TA feedback we got. Tell me if there's something you do not agree with or don't understand.
samratdebroy [4:53 PM] By the way, did anyone go to BIRKS today to fill out the sheet? If not, it's fine  but me and Gabriel are probably going to have to start looking into Data mining right off of Concordia websites.  
----- Yesterday February 4th, 2017 -----  
mukulika.dey [6:39 PM] Guys wouldn't it make more sense to have a home page that the user sees when they log in, and then they have the option to either go see their schedule or profile?  
coreylevine [6:39 PM] Yeahh I agree!  
senagav [6:39 PM] Yes actually I think that's a good idea!  
gab [6:39 PM] How would that look  
samratdebroy [6:40 PM] What do you mean exactly?  
coreylevine [6:40 PM] I was looking at the website today and I think it would make most sens to have a homepage that says "Welcome..." and then you have buttons for each page (e.g login, profile...) that you can click on to bring you to those specific pages  
samratdebroy [6:41 PM] As in an extra intermediate page that leads you to other pages?\  
jonathan [6:41 PM] but doesnt that just repeat what the navigation bar has already?  
coreylevine [6:41 PM] We could also have a little explanation of what is the website  
mukulika.dey [6:41 PM] Exactly what corey said ^  
regina.kandiah [6:41 PM] Or have the most recent updates or changes on the home page  
mukulika.dey [6:41 PM] It makes sense to have a home page that describes the website  
samratdebroy [6:43 PM] If the user has to click more things to get to what they want to get to, then doesn't that just make the website less user-friendly. Since 98% of the time, the users would log-in to see the Scheduler, wouldn't it be preferable if they were automatically redirected to a homepage that either renders Login stuff or the schedule.  
jonathan [6:43 PM] If anything we can have an about section which has info about the website  
samratdebroy [6:44 PM] You can always add a separate "about" page that describes our website  
mukulika.dey [6:44 PM] Well If we have more features or if we want other components in our website, then it wouldn't just be the schedule no?  

gab [6:44 PM] We can remove the navbar altogether and make a super modern looking webapp  
coreylevine [6:44 PM] What would that look like?  
gab [6:45 PM] Eeeh Ill try and find an image  
jonathan [6:45 PM] I personally think we should focus on getting our features up and working correctly and then deal with extra stuff like the design  
gab [6:45 PM] http://www.howdesign.com/wp-content/uploads/04571-1024x530.png (377KB)  
samratdebroy [6:46 PM] btw, just to make sure I get it. Everything rendered in the app.jsx file will render on every other page right?  
coreylevine [6:46 PM] yes  
senagav [6:46 PM] yesgab [6:46 PM]   
We should have an idea of the end design so that we code towards that direction but the aesthetic stuff should be taken care of at the end  
regina.kandiah [6:47 PM] how about keeping a homepage that has the recent changes , notifications or announcements  
samratdebroy [6:48 PM] you mean for logged in users only?  
coreylevine [6:48 PM] yes  
regina.kandiah [6:48 PM] right  
jonathan [6:49 PM] wasnt that the whole point of the email notification?   
gab [6:49 PM] Can have both too  
samratdebroy [6:49 PM] Yeah, best if you can see recent updates on the website too  
senagav [6:49 PM] I like Regina's idea  
gab [6:50 PM] How about we add an issue of creating concept art for every page and the routes?  
coreylevine [6:50 PM] What do you mean?\  
mukulika.dey [6:50 PM] Okay so why cant we do that ? That way we can have a home page and have all the things that regina suggested?  

senagav [6:52 PM] So do we all agree about having a homepage that shows the recent changes?  
coreylevine [6:52 PM] yes  
mukulika.dey [6:52 PM] I like that idea  
regina.kandiah [6:52 PM] yes  
samratdebroy [6:53 PM] I was working on #36 where the homepage was supposed to have Login or Schedule. Does this mean that the requirements of that issue are going to change now?  
senagav [6:53 PM] I was working on that too!  
samratdebroy [6:53 PM] or are we going to include recent changes with the Schedule page  
senagav [6:53 PM] No I think we should scrap that issue and change it so that we have a homepage that shows the changes it might look messy to have both the schedule and the changes on one page  
samratdebroy [6:54 PM] okay sounds good, but it should still redirect to the Login page first no? then we render the recent changes IF the user is logged in  
senagav [6:54 PM] yes ofcourse recent changes is the home page correct  
samratdebroy [6:55 PM] Btw, is there any specific reason why we are trying to combine the log-in page and other stuff into the homepage? Is it a bad web design pattern to have separate pages? Just asking because I don't know the conventions for web dev  
mukulika.dey [6:56 PM] no no we are trying to put them in separate pages no? So I'm the user, I go to the website, and then i see login  
samratdebroy [6:56 PM] "Only one homepage should exist and it should render the login components if the user is not logged in or the schedule component if the user is logged in." this was issue #36  
mukulika.dey [6:56 PM] then after logging in, i see home page  
brojam [6:57 PM] When u guys say recent changes, u mean notifications or changes to the site  
samratdebroy [6:57 PM] notifications  
brojam [6:57 PM] K good  
samratdebroy [6:57 PM] like "your TA has updated the description of Lecture 3"  
brojam [6:57 PM] Cuz recent changes to the site don't belong on the site. They belong in the documentation  


gab [6:59 PM] What does the homepage look like if the user is not logged in  
samratdebroy [6:59 PM] It should just be Log in page  
brojam [6:59 PM] The login page?  
mukulika.dey [6:59 PM] Yesss exactly  
senagav [6:59 PM] login page  
gab [7:00 PM] With register?  
brojam [7:00 PM] Well a button to registwr  
gab [7:00 PM] And when you login, what happens  
mukulika.dey [7:00 PM] when you login, you should see the homepage  
gab [7:01 PM] Homepage changes and shows buttons to access profile, schedule an logout?  
mukulika.dey [7:01 PM] with the recent updates  
brojam [7:01 PM] You guys, we could have a dashboard after the user logs ib  
gab [7:01 PM] What you're saying is that everything is on the homepage  
brojam [7:01 PM] With notifications, upcoming classes. Like a summary for the uaer  
mukulika.dey [7:02 PM] The schedule is not going to be on the homepage  
gab [7:02 PM] Ok I can try and make some concept stuff on Photoshop  
samratdebroy [7:08 PM] Btw, whenever you guys talk about the schedule, you see it as a calendar on our webpage right?  
brojam [7:09 PM] Yes  
samratdebroy [7:10 PM] because if we just export data out, we could also just have the list of classes/sections a user is subscribed to with "export" buttons here and there. We don't necessarily need a calendar schedule.  
samratdebroy [7:16 PM] Guys, can we quickly go over what we want in our home page so that I can update issue #36? So first off, are we merging log-in and register pages together so that when the user is not logged in yet, he/she sees both of those things on the home page?  
mukulika.dey [7:17 PM] Yess  

samratdebroy [7:20 PM] Secondly, can we establish what kinds of info we want to see in the homepage after logging-in. We have notifications and the list of courses/sections that the user is subscribed to. Do we add a button to navigate out of the home page and into the schedule? Do we have export/update buttons in the homepage too or just in the schedule page?  
mukulika.dey [7:23 PM] I think the homepage should have notifications on their subscribed courses, and also have buttons that allows them to navigate to the schedule and profile. And in my opinion, I think only the schedule page should have the export/update buttons, not the homepage.  
samratdebroy [7:24 PM] Okay in that case are we removing the nav bar?Where can they subscribe to courses/sections? On the homepage or just the schedule page?  
mukulika.dey [7:26 PM] I would say the schedule page, but I'm not sure about this one. We should what the others say.
gab [8:04 PM] uploaded and commented on this image: concept.jpg I threw this really quickly. This is what it could look like when the user just logged in. It would be an interactive app kind of thing.  
samratdebroy [8:06 PM] Looks really nice! We'd just need to add a table that displays recent notifications  
gab [8:06 PM] Yep  
mukulika.dey [8:14 PM] Looks cool! So I'm guessing this is what the user will see once they log in?  
samratdebroy [8:14 PM] yup  
mukulika.dey [8:14 PM] And the small button on the top right is the navigation?  
samratdebroy [8:15 PM] There wouldn't be any navigation. That's to log out One button to go to the schedule, one to go to the user profile and then there would be a huge table with all the recent notifications relevant to the user  
mukulika.dey [8:16 PM] But let's say I'm on the schedule page, and then I want to go see my profile, will we have a button for that on the schedule page? If so, then we might as well have a mini nav bar no?  
samratdebroy [8:17 PM] Good point, we could turn that small log out button into an expendable nav-bar  
mukulika.dey [8:19 PM] I really think we should all sit down and figure exactly what we want, because I think we have way too many ideas floating around. They're all great, but I would like to make sure we are all on the same page. We have a mini meeting on Monday afternoon, is that okay for everyone?  
brojam [8:47 PM] But first, we need to get the schedule on the site to work. We can't just show a new login page to the TA next Friday, we need something concrete.  

jonathan [8:48 PM] I agree  
----- Today February 5th, 2017 -----  
brojam [4:11 AM] @samratdebroy: Answer from Chris: "You'll never get IITS to give you any data. Nobody at Concordia is cooperative enough for this. I scraped it off the Concordia website. It's unreliable and painful, but the only real way of doing it, unfortunately."  
samratdebroy [1:32 PM] Yeah that's what we assumed :confused: Such a letdown Concordia is. Alright we'll look into data scraping this sprint then. I won't have time to work on it for a few days because of everything coming up in the next two weeks, but i'll try to get it done towards the end of this week.  
mukulika.dey [2:28 PM] I will still go to birks tmr morning and speak to them. If we can get a csv file with old data, it's still better than nothing. If we get the access by this week then great but If they say that it's going to take more than 2 weeks, then we have to go ahead with data mining, because we don't have enough time. Either ways, we can everything know for sure tomorrow.  
mukulika.dey [9:02 PM] Reminder: Meeting tomorrow 2-2:30 pm. I will let you know about the meeting location tomorrow.  
