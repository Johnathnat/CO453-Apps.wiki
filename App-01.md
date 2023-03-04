# App01: Distance Converter
## Description
This is a distance converter. It is a Java program that allows you to convert distance between three units of measurement - meters, feet, and miles. The program prompts the user to select the unit they want to convert from and the unit they want to convert to. Then, the user inputs the distance in the selected unit, and the program converts it to the desired unit of measurement.

The program includes methods to convert between each pair of units, using appropriate conversion factors. Additionally, the program uses input validation to ensure that the user enters a valid distance and handles invalid input by prompting the user to enter a valid distance.

The output of the program includes the original distance entered by the user, along with the converted distance rounded to two decimal places, to ensure accuracy in the conversion.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*

![system](https://user-images.githubusercontent.com/114746425/222919219-e7c503b9-a94e-4dcc-a11f-cf67b41cfc1a.png)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Test1](https://user-images.githubusercontent.com/114746425/222919220-3306c7f5-3dca-4015-8ba6-05d3bd14cf49.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Broke test (2)](https://user-images.githubusercontent.com/114746425/222919593-802c3d40-19ef-4d26-b646-bcdb0356c097.jpg)
### Screen Shot 3 
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
![Broke test](https://user-images.githubusercontent.com/114746425/222919218-589f7830-b590-4a9c-b6fe-4f5545d06e91.png)

### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.




### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 5.0 miles = 26400.00 feet | met expectation |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 26400.00 feet = 5.00 miles | met expectation |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 5.0 miles = 8046.72 meters | met expectation |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 8046.72 meters = 5.00 miles | met expectation |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 5.0 meters = 16.40 feet | met expectation |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 16.40 feet = 5.00 meters | met expectation |

### Valid Black Box Screenshots
![Test all 6](https://user-images.githubusercontent.com/114746425/222923535-37aaea1f-b29d-4ae4-8ace-21723771867b.png)


### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Invalid input. Please enter a valid number. & code repeated | acted as expected |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Distance cannot be negative. Please enter a positive number. & code repeated | acted as expected |
| 03 | Invalid unit choice | choice = 55 | Error Message & repeat | Input cannot be more than 3. Please enter a valid input: & code repeated | acted as expected |
| 04 | Invalid unit choice | choice = -2 | Error Message & repeat | Input cannot be negative. Please enter a valid input: & code repeated | acted as expected |

### Invalid Black Box Screen shots
![Test all 4](https://user-images.githubusercontent.com/114746425/222923913-c298d2a4-15e5-4807-ad83-2ac19df8273d.png)

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement: It could have a more user friendly interface for choosing the from and to units.
2. Improvement: It could be in C# but I had a lot of issues with my VSC so I did it in java.
3. Extension: Be able to choose more units other than Feet, meters & miles. Kilometres and yards for example.
4. limitation: You can't enter the measurement and cycle through the options witch I would have liked to do.
5. Extension: Have it on a mobile application with graphics.
