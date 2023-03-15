# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
*to be inserted by the student*
### UML: Class Diagram 
![image](https://user-images.githubusercontent.com/114746425/225355169-7316302c-3997-4eb9-b24f-4096a6fd5d0e.png)
![image](https://user-images.githubusercontent.com/114746425/225355347-f5773c89-8dbe-4a1c-87e0-a1debd407c8e.png)
## Testing

### Console Screen Shot
*Screen shots to be inserted by the student, should include examples of each of the 3 output methods using a unique list of student names*

![image](https://user-images.githubusercontent.com/114746425/225462749-d4d35db4-ae23-4ba7-81e4-a7a810f6b871.png)
![image](https://user-images.githubusercontent.com/114746425/225462769-f1053ade-8c48-4ec6-902b-9efee2860e82.png)


### Results of Testing
#valid testing
 Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Normal | Student name = John, Grade = 76| code progressed | code progressed |  |
| 02 | Normal 10 students | Student names x10, Grades = 0-100| output table lowest, highest & mean scored | code progressed |  |
| 03 | Normal 20 students | Student names x20, Grades = 0-100| output table lowest, highest & mean score |  |  |

#Invalid testing
 Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Incorrect input | Student name = John, Grades = seventy| error try again | Please enter a valid integer:  |  |
| 02 | incorrect calculation | Student names x10, Grades = 0| mean=0, highest score= 0 lowest score= 0 | Mean mark of the group: 0.0, Student with highest mark: a (0), Student with lowest mark: a (0) | it then sorts the students alphabetically when deciding highest and lowest |
| 03 | incorrect calculation | Student names x10, Grades = 100| mean=100, highest score= 100 lowest score= 100 | Mean mark of the group: 100.0, Student with highest mark: a (100), Student with lowest mark: a (100) | it then sorts the students alphabetically when deciding highest and lowest |



## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension: A Mobile phone version of the App which can save, open and edit the student and their marks
2. Improvement: Have a more user friendly UI like a webpage or mobile app
3. limitation: Can only display data as text it would be better with graphics
4. Improvement: Have gaps between the students when entering data so it is easier to read
5. Extension: being able to change what the score is out of for example maximum marks could be 200 or 80