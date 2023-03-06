# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
### UML Class Diagram
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    
![app2 normal run ss1](https://user-images.githubusercontent.com/114746425/222981735-a7e3593b-e58a-4235-80b4-93f1d1d07f7f.png)   

### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Correct Choice 1 | 1 | code progressed | code progressed |  |
| 02 | Underweight min | weight = 90Lb, height = 6' 4" | BMI = 12 | Your BMI is 10.95 | Not very accurate |
| 03 | Underweight max | weight = 145Lb, height = 6' 4" | BMI = 18 | Your BMI is 17.65 | Not very accurate |
| 04 | Normal min | weight = 150Lb, height = 6' 4" | BMI = 18.5 | Your BMI is 18.26 | 0.24 off |
| 05 | Normal max | weight = 195Lb, height = 6' 4" | BMI = 24 | Your BMI is 23.73 | Off by 0.27|
| 06 | Overweight min | weight = 200Lb, height = 6' 4" | BMI = 25 | Your BMI is 24.34 | Off by 0.66 |
| 07 | Overweight max | weight = 240Lb, height = 6' 4" | BMI = 29 | Your BMI is 29.21 | over by 0.21 |
| 08 | Obese min | weight = 245Lb, height = 6' 4" | BMI = 30 | Your BMI is 29.82 | off by 0.17 |
| 09 | Obese max | weight = 300Lb, height = 6' 4" | BMI = 40 | Your BMI is 36.51 | off by 4.49 |
| 10 | Correct Choice 2 | 2 | code progressed | code progressed |  |
| 11 | Underweight min | weight = 45.5kg, height = 1.93m | BMI = 12 | Your BMI is 12.22 | 0.22 over |
| 12 | Underweight max | weight = 68.2kg, height = 1.93m | BMI = 18 | Your BMI is 18.31 | 0.69 over |
| 13 | Normal min | weight = 70.5kg, height = 1.93m | BMI = 18.5 | Your BMI is 18.93 | 0.43 off |
| 14 | Normal max | weight = 90.9kg, height = 1.93m | BMI = 24 | Your BMI is 24.40 | Over by 0.40|
| 15 | Overweight min | weight = 93.2kg, height = 1.93m | BMI = 25 | Your BMI is 25.02 | over by 0.02 |
| 16 | Overweight max | weight = 110kg, height = 1.93m | BMI = 29 | Your BMI is 29.53 | over by 0.53 |
| 17 | Obese min | weight = 112kg, height = 1.93m | BMI = 30 | Your BMI is 30.07 | off by 0.07 |
| 18 | Obese max | weight = 150kg, height = 1.93m | BMI = 40 | Your BMI is 40.27 | off by 0.27 |


### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Incorrect choice | 3 | Incorrect try again | Invalid choice. Please choose 1 or 2 & code repeated | worked as expected |
| 02 | Incorrect choice | Imperial | Incorrect try again | Invalid input. Please enter 1 or 2. & code repeated | worked as expected |
| 03 | Invalid Weight Imperial | weight = -300 | Incorrect try again | Invalid input. Please enter a number. & code repeated | worked as expected |
| 04 | Invalid Height Imperial | height = 6 14 | Incorrect try again | Invalid height. Please enter positive numbers for feet and inches less than 12. & code repeated | worked as expected |
| 05 | Invalid Weight Metric | weight = 97Kg  | Incorrect try again | Invalid input. Please enter a number. & code repeated | worked as expected |
| 06 | Invalid Height Metric | height = -2.00 | Incorrect try again | Invalid height. Please enter a positive number. & code repeated | worked as expected |
*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement: Have a more graphical and user friendly interface
2. Improvement: write it in C#
3. Extension: Allow the user to change between app 1 and app 2
4. Limitation: isn't very accurate if not the average height I could add code that cold compensate for this by adding or subtracting the average tolerance
5. Improvement: add a different calculator for children 