#### **Date**: 
Mon, 11 Jan 2021
#### **Time**:
11:00 hrs
#### **Location**:
Google Meet
#### **Attendees**:
  * Rafic El Kouche
  * Tammy Tran
  * Wilkie Wong    


## Agenda Topics
### **Topic A**: 
Review completed tasks  
### **Time Allotted**:    
100 minutes
### **Description**: 
* went through routes and decided to change/add the following:
  - [x] /users/:user_id/quizzes/:quiz_id EDIT => form to edit an individual quiz
  - [x] /quizzes/:quiz_id/attempts GET => will display all the attempts for a given quiz
  - [x] /quizzes/:quiz_id/attempts POST => add a new attempt once a quiz is submitted 
  - [x] /quizzes/:quiz_id/attempts/:attempt_id GET => Display the score for a particular attempt
  - [x] /quizzes/:quiz_id DELETE to /users/:user_id/quizzes/:quiz_id DELETE (should only be accessible for users)
  - [x] /quizzes/:quiz_id PUT to /users/:user_id/quizzes/:quiz_id PUT (should only be accessible for users)
  - [x] /quizzes/:quiz_id GET to quizzes/:quiz_URL GET (this is something that should be accessible by a quiz owner or a quiz taker)
* discussed changes to the database helper methods as required by the routers (users/quizzes)
  - refer to [PLANNING.md](https://github.com/ohoktnt/Quiz-app/blob/master/PLANNING.md) for all the methods under database-helpers
### **Action Items**:  
none
___

### **Topic B**: 
Discuss task allocation
### **Time Allotted**: 
20 minutes
### **Description**: 
Divided the back-end tasks among the team
### **Action Items**: none
| Item                                   | Person Responsible  | Deadline  |
| ---------------------------------------|:-------------------:| ---------:|
| Test all the quizzes endpoints using the DB methods | Rafic El Kouche     | 12-Jan-21 |
| Start working on the homepage backend                 | Rafic          | 12-Jan-21 |
| work on login/logout/registration back-end  | Tammy Tran         | 12-Jan-21 |
| Test all the users endpoints using the DB methods                      | Tammy Tran         | 12-Jan-21 |
| Create all the DB helper methods as per planning.md                      | Wilkie Wong       | 12-Jan-21 |
| Seed the database                      | Wilkie Wong       | 12-Jan-21 | 

___
## Next Meeting
Scheduled on the *12th of Jan at 11:00 hrs*