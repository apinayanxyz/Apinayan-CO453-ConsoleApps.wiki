# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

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

## UML Design
### Activity Diagram

### Class Diagram
![Class Diagram](https://github.com/apinayanxyz/Apinayan-CO453-ConsoleApps/blob/6b6337f2799e1aadda78e20e490ff81305c182d0/Images/Picture1.png)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%203%20Conversion.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | expected result |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | expected result |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69 | expected result |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | expected result |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | expected result |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | expected result |

## Evaluation
1. Add more units to the program
2. Used separate classes for units and values 
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
