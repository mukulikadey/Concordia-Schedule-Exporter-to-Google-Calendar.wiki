[Sprint 5-Test Case Results.pdf](https://github.com/mukulikadey/SOEN341-Group1/files/908575/Sprint.5-Test.Case.Results.pdf)


Given I am a user,   
When I enter valid credentials,   
Then I should be redirected to my homepage.   

Given that I’m logged in as a user    
And I am redirected to the homepage    
When I navigate to the “add a course” search bar    
And I enter a course     
Then all the possible sections should be displayed      

Given that I’m logged in as a user     
And I am redirected to the homepage      
When I navigate to the “add a course” search bar      
And I enter my desired course      
Then my course will be added to the database     
And be displayed on my homepage      

Given that I’m logged in as a user       
And I am redirected to the homepage    
When I navigate to the “add a course” search bar   
And I enter a course that does not exist    
Then a error message will be displayed    

Given that I am logged in    
And I am on CUSE website    
And I have added my desired courses    
And are displayed on my homepage     
When I want to remove a course    
And I hover over my selected course     
Then an “x” button will appear     

For Sprint 5 this was Manually Tested. Result = PASSED
Given that I am a valid user,    
And that I am logged in,    
And that I am on the schedule page     
When I click “export schedule”      
Then my schedule is exported to my google calendar     

For Sprint 5 this was Manually Tested. Result=PASSED    
Given that I am a TA or professor     
And I am logged in and on the schedule page,   
When I click on a course,     
Then I will be able to modify the course description.     

Given I am logged in,    
And I navigate to the top right corner,     
When I click on the dropdown menu,     
And I click on the schedule page     
Then I should be redirected to the schedule page.     

Given I am logged onto the CUSE website       
And I am not a professor nor a TA assigned by a professor   
When I navigate to the Schedule page   
And try to edit a description   
Then there will be no field available to edit    


Manually Tested for Sprint 5   Result:PASSED
Given I am subscribed to a course   
When my TA or professor of that course edits the course description   
Then there will be a notification shown at the top    

Manually Tested for Sprint 5  Result:PASSED
Given I am on the CUSE website    
And I have a notification    
When I view the notification    
Then I should be able to delete it    

Given I am a professor   
When I log into CUSE   
Then there will be a section on the page for me to add a TA   

Given I am a student     
When I log into CUSE   
Then I will not be able to add a TA    