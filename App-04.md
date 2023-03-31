# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

[2022 Example of Partial Refactor](https://github.com/BNU-CO453/ConsoleAppAnswer)    
[Friday 24/03 2023 Example Refactor](https://github.com/BNU-CO453/FridayApps/tree/13Clock)    


You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
*to be replaced by the student*      
[Example Use Case Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Diagrams/App04%20UseCaseDiagram.pdf)

### UML: Class Diagram
*to be replaced by the student*      
![image](https://user-images.githubusercontent.com/114746425/229099108-8f4419ce-1f48-4129-9022-3e85f827a561.png)

## Testing
*Just add a screen shot of the 9 features listed*
### Test functions 1 & 2
![image](https://user-images.githubusercontent.com/114746425/229101048-5ab66455-718a-4691-abe3-9ebaa5446339.png)
### Test function 3
![image](https://user-images.githubusercontent.com/114746425/229101448-60a9b250-bf2a-47f0-95ea-a1669759256c.png)
### Test function 4 & 5
![image](https://user-images.githubusercontent.com/114746425/229102171-0371dc21-621d-40dc-a4d0-c18b2a168c38.png)
### Test Function 6 & 7
![image](https://user-images.githubusercontent.com/114746425/229102610-6f04e420-47b6-443b-b62a-c83f70245980.png)
### Test Function 8
![image](https://user-images.githubusercontent.com/114746425/229102898-fe07242a-bcfc-42aa-a768-85bc3f94e459.png)
### Test function 9
![image](https://user-images.githubusercontent.com/114746425/229103346-4d41502a-1767-4430-aabe-64e44faae2d9.png)

### Completed List after all tests
![image](https://user-images.githubusercontent.com/114746425/229103205-27dc9383-113b-47d8-a0f0-348957443479.png)

### Black Box Testing
*NONE*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement. Have the information displayed on a webpage
2. Limitation as it is only console based the images don't appear 
3. Improvement. Have it so that when the author only list is printed it looks more like the display all
4. Extension. Make it so that when you click on the (Click here) option it reveals the comments
5. Limitation. You cant see the list when you are asked to remove, like or comment on a post.

