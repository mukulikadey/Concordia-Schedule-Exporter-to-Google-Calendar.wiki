Conversation: February 16 - February 22

Channel history
  [2017-02-17T13:56:46Z] coreylevine: Hi guys, I just want to show you how picky Travis is with syntax! I'll go though and fix the syntax errors but please take a look at the errors and try not to repeat them!
  
  [2017-02-17T14:31:53Z] samratdebroy:  For the descriptions sure, since they'll be leaves in our data structure, we can initialize them to something like " No description given". But for the subscribers, since they are objects that contain a list of key-value pairs, I wasn't sure how to implement it in Excel. Empty objects can't exist on Firebase, but you can write to non-existent objects as they will be automatically created when you write to a path that doesn't exist yet.
  
  [2017-02-17T14:32:05Z] samratdebroy: &gt;We don't have a notion of records.  We just have one big tree of data that you can modify at will.  In a plain record store it might make sense to create a "mike" record in the "users" table and later test for its existence or delete it.  But in Firebase, you can write to /users/ or /users/mike or /users/mike/name or /users/mike/name/first, and these are all fundamentally the exact same operation (updating an arbitrary location in the tree with new data).
&gt;So what should happen if you write to /users/mike/name but you didn't first "create" /users or /users/mike ?  Our answer is that these intermediary locations automatically come into existence.  Similarly, if you write to /users/mike/name and then remove it, what should happen to /users/mike now?  Rather than it being an "empty" record that you have to delete (even though you never explicitly created it), it just goes out of existence, as if you never created anything there in the first place.
  
  [2017-02-17T14:33:02Z] gab: So we could put null in subscribers so that Firebase doesn't ignore it
  
  [2017-02-17T14:33:59Z] samratdebroy: Right, but that's the same as not having anything there at all
  
  [2017-02-17T14:34:25Z] gab: It's just that if someone looks at a single course, that person at least knows there is the possibility of having subscribers
  
  [2017-02-17T14:34:43Z] gab: It's to keep consistency between every course
  
  [2017-02-17T14:34:49Z] samratdebroy: Because when we read the subscribers value, we will get a null whether or not its there and when we write to it then it will automatically be created by Firebase
  
  [2017-02-17T14:37:20Z] samratdebroy: hmm, I don't see the need for it, but I also don't really see how it can be an issue. So we can add it if you want, but we can't give it a value of NULL since it would otherwise be deleted by Firebase. We need to give it another placeholder value like 0, FALSE or "N/A"
  
  [2017-02-19T20:12:38Z] samratdebroy: Okay, so I've finished restructuring the data
  
  [2017-02-19T20:12:50Z] samratdebroy: Here's how it's going to be structured:
  
  [2017-02-19T20:13:30Z] samratdebroy: At the root, there will be three nodes (course, sections and users)
  
  [2017-02-19T20:16:01Z] samratdebroy: *course* - This contains the full list of courses we got from IITS' .csv file where each   subsection is its own object with a key of the format Subject (e.g. SOEN) + Catalog (e.g. 341) + section (S-SX) + pat number (a number that is 1 when we have a tutorial or lecture, otherwise represents the lab number (e.g 5 for the fifth lab in that section))
  
  [2017-02-19T20:19:27Z] samratdebroy: It's important to note that I DID NOT add the empty "subscribers" or "timetable" fields since we concluded on last Friday's meeting that this would add unnecessary logic (with no added benefit) and that no one else other than ourselves would even look at the Firebase database (so they won't question why some courses have subscribers while others don't )
  
  [2017-02-19T20:20:49Z] samratdebroy: *users* - This is the same old *users* node that we had in the last structure of the database with the list of courses that a user is subscribed too. Nothing has been changed in this field.
  
  [2017-02-19T20:29:16Z] samratdebroy: *sections* - this is a NEW node that was never previously implemented. Given that our courses node has been denormalized to the point where each key is specific to the level of subsections, we need a quick way to access a course number and see the list of sections within it without pulling the entire courses database. The keys within the sections node are simply the course number (e.g. AERO201) which each hold sections (e.g TJ-X) as separate objects. This means we can simply read the list of keys within the path sections/AERO201 to receive the full list of sections that exist within the course. Additionally, each of these sections objects contains the Maximum Pat number that can be associated with that section. That means if the path sections/AERO201/TJ-X returns MaxPat = 6, then we know that section has six labs associated with it and that our courses database will have labs AERO201TJ-X1 to AERO201TJ-X6.
  
  [2017-02-19T20:49:07Z] gab: Did you automatically generate the sections node?
  
  [2017-02-19T20:50:40Z] gab: And I understand the sections node is for searching purposes on the user side
  
  [2017-02-19T20:55:36Z] samratdebroy: Yeah more or less, I used excel functions to generate JSON formated cells
  
  [2017-02-19T21:56:29Z] samratdebroy:  Here's the excel file I used to make the JSON code for the "sections" node.  Here's the updated version, there was a small mistake in the last one. But this sheet is goodd
  
  [2017-02-19T21:57:23Z] samratdebroy: This is the JSON file that I will upload to Firebase and overhaul the entire database we have. It has "users", "course" and "sections"
  
  [2017-02-19T21:57:47Z] samratdebroy: This is JUST the ""sections" JSON file so that you can have a look at the format
  
  [2017-02-19T22:12:23Z] samratdebroy: The character '#' isn't supported by Firebase -_-
  
  [2017-02-19T22:12:39Z] samratdebroy: every course has a "Course #" section
  
  [2017-02-19T22:12:47Z] samratdebroy: have to refactor all that
  
  [2017-02-19T22:18:39Z] samratdebroy: OKAY JESUS ITS DONE
  
  [2017-02-19T22:18:48Z] samratdebroy: IT FINALLY WORKS AND IS ON FIREBASE
  
  [2017-02-19T22:19:21Z] samratdebroy: EVERYTHING UP TO DATE WITH USERS SECTIONS AND COURSES READY TO BE UPLOADED TO FIREBASE
  
  [2017-02-19T22:19:34Z] samratdebroy: I am so sorry for constantly spamming you guys, but it's over now :')
  
  [2017-02-20T21:34:59Z] samratdebroy: Yo <@U3UG2TZB2> are you still working on fetching the sections data?
  
  [2017-02-20T21:35:12Z] gab: Yeah I can get them to print on the console
  
  [2017-02-20T21:35:17Z] samratdebroy: okay nice
  
  [2017-02-20T21:35:55Z] samratdebroy: Is it a function that takes in a course number string (eg. SOEN301) and spits out an array of sections?
  
  [2017-02-20T21:36:03Z] gab: yes\
  
  [2017-02-20T21:36:07Z] samratdebroy: kk
  
  [2017-02-20T21:36:09Z] samratdebroy: hmm
  
  [2017-02-20T21:36:31Z] gab: I can create a branch and push it if you want to have a look
  
  [2017-02-20T21:36:38Z] samratdebroy: yes please
  
  [2017-02-20T21:36:53Z] gab: Ok let me just tidy up something
  
  [2017-02-20T21:37:25Z] samratdebroy: I could maybe look into adding courses based off a selected section
  
  [2017-02-20T21:38:12Z] gab: Adding it to the user coursearray?
  
  [2017-02-20T21:38:34Z] samratdebroy: yeah, but more importantly, adding that user as a subscriber to the course
  
  [2017-02-20T21:43:57Z] gab: One problem is, when I print out "sections" it seems to print a Promise...not sure what that is
  
  [2017-02-20T21:44:16Z] gab: If I try to console log sections in firebase.js before returning it, I get a proper array
  
  [2017-02-20T21:44:20Z] samratdebroy: a promise like a multithreading promise?
  
  [2017-02-20T21:44:26Z] gab: No clue
  
  [2017-02-20T21:44:49Z] gab: But you can look into it and see the payload. If I try to print out sections.payload in index_home, it gives me undefined
  
  [2017-02-20T21:44:52Z] samratdebroy: hmm okay I'll look into it
  
  [2017-02-20T22:00:49Z] senagav: I looked at it, its because you did sections= method the method has a promise in it
  
  [2017-02-20T22:01:15Z] senagav: When you want to store the return payload of the method you need to use reducers
  
  [2017-02-20T22:01:25Z] samratdebroy: handleForm()
  {
    var sections = this.props.getSections(this.state.course_name);
    console.log(sections);
  }
  
  [2017-02-20T22:01:27Z] samratdebroy: this line?
  
  [2017-02-20T22:01:35Z] senagav: Right exactly
  
  [2017-02-20T22:02:07Z] senagav: So we need to make use of reducers here, because they store the payload of the actions being called 
  
  [2017-02-20T22:03:13Z] samratdebroy: so he just has to use this.props.databaseInfo.sections ?
  
  [2017-02-20T22:03:14Z] senagav: I saw that sections was added as a property to the databse reducer, we should have a completely separate reducer for it, because when we call the method after we call the getusercourses method the usercourses in the databse reducer will be lost
  
  [2017-02-20T22:03:29Z] samratdebroy: ohhhh
  
  [2017-02-20T22:03:57Z] gab: Shouldn't we have a reducer for user courses too then?
  
  [2017-02-20T22:04:33Z] senagav: Ya we do its called databse now we should change the name of thar reducer to usercourses
  
  [2017-02-20T22:04:35Z] samratdebroy: So it's a one to one relationship? we need one reducer per read request?
  
  [2017-02-20T22:04:42Z] gab: Ok
  
  [2017-02-20T22:05:03Z] senagav: If the requests have something to do with eachother then we leave them in the same reducer
  
  [2017-02-20T22:05:18Z] senagav: For example updating information in this case we use the same reducer
  
  [2017-02-20T22:05:30Z] senagav: Because we want our props to hold the updated info
  
  [2017-02-20T22:06:30Z] samratdebroy: okay makes sense
  
  [2017-02-20T22:09:21Z] gab: I see now
  
  [2017-02-20T22:10:24Z] senagav: I fixed it
  
  [2017-02-20T22:10:31Z] senagav: Do you want me to push the changes
  
  [2017-02-20T22:10:39Z] gab: Sure
  
  [2017-02-20T22:11:02Z] samratdebroy: lol we should probably start letting each other know when we start working on something
  
  [2017-02-20T22:11:23Z] gab: Yeah I think we were all working on fixing it hahah
  
  [2017-02-20T22:11:27Z] samratdebroy: I feel like we're duplicating work a lot because some of us end up doing the same things at the same time
  
  [2017-02-20T22:11:48Z] samratdebroy: Hahaha, I had a feeling you two were working on this, so I was looking at other stuff 
  
  [2017-02-20T22:15:13Z] samratdebroy: So now say that we have an onclick function for the sections and a user decides to add a specific section to their course list. Then to push that info to the database would I make a new Reducer or just use the databse.js one since it's already dealing with the users/uid/coursearray data
  
  [2017-02-20T22:15:36Z] samratdebroy: do I make a new case like ADD_USER_COURSE in that reducer?
  
  [2017-02-20T22:16:10Z] gab: Isn't it a new one because you need to access a different root?
  
  [2017-02-20T22:17:15Z] gab: Oh I see what you mean. We're going to read from one root and write into another
  
  [2017-02-20T22:17:15Z] samratdebroy: It's the same root as the getUserCourses method
  
  [2017-02-20T22:17:28Z] samratdebroy: oh no sorry
  
  [2017-02-20T22:17:29Z] samratdebroy: I meant
  
  [2017-02-20T22:18:04Z] samratdebroy: the databse.js right now is used to get data from the /users root, when we push things into that same root, do we use the same reducer?
  
  [2017-02-20T22:18:14Z] gab: I would think so yes
  
  [2017-02-20T22:18:19Z] samratdebroy: kk
  
  [2017-02-20T22:24:00Z] samratdebroy: Just realized we don't have the course title in the database provided by IITS -_-
  
  [2017-02-20T22:25:08Z] samratdebroy: so in our home page instead of having something nice like " intro to digital circuit designs" you'll have just the course numbers
  
  [2017-02-20T22:25:40Z] gab: Hmmm...we could get the names of some courses for demo purposes
  
  [2017-02-20T22:26:03Z] gab: Or spend a ridiculous amount of time putting then manually
  
  [2017-02-20T22:26:55Z] samratdebroy: Or spend a ridiculous amount of time setting up a WebScraper...
  
  [2017-02-20T22:28:03Z] gab: Still less time than doing it manually...probably
  
  [2017-02-20T22:28:40Z] samratdebroy: yup but that's a lot of extra work for such a small feature
  
  [2017-02-20T22:28:54Z] samratdebroy: We should leave that for sprint 4/5 lol
  
  [2017-02-20T22:29:04Z] samratdebroy: maybe just concentrate on the more vital stuff for now
  
  [2017-02-20T22:30:11Z] coreylevine: I don't think it's necessary to have the course names for sprint 3
  
  [2017-02-20T22:30:27Z] coreylevine: Also, if it's easier to put them in manually I can do it
  
  [2017-02-20T22:30:51Z] coreylevine: Just tell me how to do it and I'll do it whenever I have free time
  
  [2017-02-20T22:31:23Z] samratdebroy: We don't need it for now imo. I think I'll just automatically fill the "coursename" field with coursenumber + Lecture section for now
  
  [2017-02-20T22:38:11Z] samratdebroy: <@U3UP6A3GV> I've seen the .then() function online before, but I'm not sure what exactly it;s doing
  
  [2017-02-20T22:38:22Z] samratdebroy: can you quickly explain?
  
  [2017-02-20T22:41:16Z] samratdebroy: oh its to resolve the promise
  
  [2017-02-20T22:41:19Z] senagav: As far as I understand when you do a promise.then(callbckfunction) it essentially tries the promise if the promise is successful it goes ahead and does the callback function you put in the then, so if success then do the following
  
  [2017-02-20T22:41:43Z] samratdebroy: okay that sounds good
  
  [2017-02-20T22:48:41Z] samratdebroy: Okay does this make sense: In order to add courses through the add courses button, we first need to refactor the code that displays the list of courses from using the .once function to the .on function. The way we have it right now, even if a user adds a course, they won't see the difference until they refresh the page.
  
  [2017-02-20T22:49:00Z] samratdebroy: So we need an active listener and deal with adding children
  
  [2017-02-21T17:51:47Z] samratdebroy: So I added the redux-thunk middleware in the databaseRW branch, this is to handle the firebase .on function. Otherwise there's problems with redux where we can't change the contents of the props without dispatching new actions. I used this so that every time there's a change in the FirebaseDB, the .on function will dispatch a new action instead of returning a static value.
  
  [2017-02-21T17:53:03Z] gab: I'm working on displaying the sections result so that we can further work on the backend and the adding of classes
  
  [2017-02-21T17:54:46Z] samratdebroy: okay that sounds good. after that we can actually start adding courses.
  
  
  