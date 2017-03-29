Results for Automated Tests during Regression Testing of Sprint 4:

![](https://cloud.githubusercontent.com/assets/15826622/24461741/14d76604-1470-11e7-9925-9ae5abfb6239.jpg)



![](https://cloud.githubusercontent.com/assets/15826622/24461744/17110204-1470-11e7-9e42-0efa40fc3c72.jpg)




![](https://cloud.githubusercontent.com/assets/15826622/24461746/18c1942e-1470-11e7-9510-3ad8d416b80d.jpg)

Unit Test Cases:  

1.   

**Given** I am a user,   
**When** I enter valid credentials,  
**Then** I should be redirected to my homepage.  

2.
**Given** that I’m logged in as a user   
**And** I am redirected to the homepage  
**When** I navigate to the “add a course” search bar   
**And** I enter a course  
**Then** all the possible sections should be displayed  

3.  


**Given** that I’m logged in as a user   
**And** I am redirected to the homepage   
**When** I navigate to the “add a course” search bar  
**And** I enter my desired course   
**Then** my course will be added to the database   
**And** be displayed on my homepage  



4.

**Given** that I’m logged in as a user   
**And** I am redirected to the homepage   
**When** I navigate to the “add a course” search bar   
**And** I enter a course that does not exist   
**Then** a error message will be displayed   



5. For Sprint 4 this was manually Tested. Result=PASSED

**Given** that I am a student   
**And** I am logged into CUSE website    
**And** I have added my courses   
**When** I navigate to the Schedule Page    
**Then** my courses should be populated onto the calendar    


6. 

**Given** that I am logged in    
**And** I am on CUSE website   
**And** I have added my desired courses   
**And** are displayed on my homepage   
**When** I want to remove a course    
**And** I hover over my selected course   
**Then** an “x” button will appear  

7. For Sprint 4 this was Manually Tested. Result = PASSED

**Given** that I am a valid user,   
**And** that I am logged in,   
**And** that I am on the schedule page   
**When** I click “export schedule”    
**Then** my schedule is exported to my google calendar   



8. For Sprint 4 this was Manually Tested. Result=PASSED

**Given** that I am a TA or professor   
**And** I am logged in and on the schedule page,   
**When** I click on a course,   
**Then** I will be able to modify the course description.    



9.
**Given** I am logged in,   
**And** I navigate to the top right corner,   
**When** I click on the dropdown menu,   
**And** I click on the schedule page   
**Then** I should be redirected to the schedule page.

