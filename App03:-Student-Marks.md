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

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Testing

### Console Screen Shot

#### Menu of App
![image](https://user-images.githubusercontent.com/103939256/225898017-6c8ce00c-3c4b-452d-8393-1c0de7ea06c8.png)

#### Choosing the first option
![image](https://user-images.githubusercontent.com/103939256/225898155-6ff9e6d6-3b44-48d5-907d-1dd7b638e5da.png)

#### Inputting a score that is too high or low
![image](https://user-images.githubusercontent.com/103939256/225898234-a413b094-06af-4489-8880-55ea3ec1c3da.png)

#### Returning to menu after task has been done
![image](https://user-images.githubusercontent.com/103939256/225898298-dec10977-7822-4e7b-9432-0b1ad01649a9.png)

#### Showing all grades and marks
![image](https://user-images.githubusercontent.com/103939256/225898477-1c4acb83-0ab0-4fdb-808a-b9f91ac3bd48.png)

#### Showing max value, min value and median of scores
![image](https://user-images.githubusercontent.com/103939256/225898589-ce413a6c-73bb-48d7-86a0-cc4c4124c087.png)

#### Exiting app
![Menu](https://user-images.githubusercontent.com/103939256/225897832-8ff40ba6-de53-45f1-bc38-46959cb7e651.png)

### Results of Unit Testing
#### Tests for menu

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|---|:---:|:---:|:---:|:---:|:---:|
| 01 | Menu test | 1 | Moves into score input method | Moves into score input method | expected result |
| 02 | Menu test | 2 | Moves onto printing scored method | Moves onto printing scored method | expected result |
| 03 | Menu test | 3 | Moves onto printing median and max/min values | Moves onto printing median and max/min values | expected result |
| 04 | Menu test | 4 | exits program | exits program | expected result |
| 05 | Menu test | 5 | restarts menu options and allows for the user to input a value again | restarts menu options and allows for the user to input a value again | expected result |

##### Tests using scores

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|---|:---:|:---:|:---:|:---:|:---:|
| 01 | Score boundary check | -5 | Output that is is invalid | Outputted that it was invalid | allows the user to redo that score |
| 02 | Score boundary check | 101 | Output that is is invalid | Outputted that it was invalid | allows the user to redo that score |
| 03 | Score boundary check | 50 | Accept score | Score accepted | Moves on to next student |
| 04 | Median test | All scores 90 | 90 | 90 | expected result |
| 05 | Median test | Varied scores | 64.1 | 64.1 | expected result |
| 06 | Max value test | Score range of 90-99 | Max=99 | max=99 | expected result |
| 07 | Max value test | Score range of 0-50 | Max=50 | max=50 | expected result |
| 08 | Min value test | Score range of 90-99 | Min=90 | min=90 | expected result |
| 09 | Max value test | Score range of 0-50 | Min=0 | min=0 | expected result |

## Evaluation
### Improvements and new features
1. Prevent program from crashing if string value is given for scored
2. Add more text to allow for app to be easier to use/view
3. Add option to show the distribution of grades between the list
4. Adjustable list size
5. Use classes for Student name, scores and grade