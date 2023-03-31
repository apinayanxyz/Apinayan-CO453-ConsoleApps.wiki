# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).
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

## Design

### UML: Class Diagram

![image](https://user-images.githubusercontent.com/103939256/229089212-6b758d1a-aa24-491a-b048-a8d3bcd2ed10.png)

## Testing

##### Menu options and input

![image](https://user-images.githubusercontent.com/103939256/229088900-4be143a1-10e0-4c21-aa57-d7a0a86ee0fa.png)

##### Adding message posts

![image](https://user-images.githubusercontent.com/103939256/229088678-eb83921f-1225-46ea-bd9e-92fb673b3a6a.png)

##### Adding photo posts

![image](https://user-images.githubusercontent.com/103939256/229088344-5f1fe092-86ac-470c-95f2-68bf473245a9.png)

##### Displaying all posts

![image](https://user-images.githubusercontent.com/103939256/229088742-fd16ce43-7ba1-41c7-831f-34f3f936fb27.png)

##### Displaying from a certain author

![image](https://user-images.githubusercontent.com/103939256/229088820-da8fe106-9713-4df6-b69d-2105f12f25f7.png)

##### Liking posts

![image](https://user-images.githubusercontent.com/103939256/229089079-3a3847be-2c45-4a9e-8564-c325598696cb.png)

##### Displaying posts with likes

![image](https://user-images.githubusercontent.com/103939256/229089140-00d572ee-90b2-44a4-a479-cfae49a60660.png)

### Black Box Testing
Menu tests

| No | Proposed Test       | Data Entered     | Expected Result                | Actual Result                  | Comments |
|:--:|---------------------|------------------|--------------------------------|--------------------------------|----------|
| 01 | Entering menu input | 1                | Opens Create text post method  | Opens Create text post method  | expected |
| 02 | Entering menu input | 2                | Opens Create image post method | Opens Create image post method | expected |
| 03 | Entering menu input | 3                | Opens like post method         | Opens like post method         | expected |
| 04 | Entering menu input | 4                | Opens DisplayAll method        | Opens DisplayAll method        | expected |
| 05 | Entering menu input | 5                | Opens DisplayFromAuthor method | Opens DisplayFromAuthor method | expected |
| 06 | Entering menu input | 6                | Opens DisplayWithLikes method  | Opens DisplayWithLikes method  | expected |
| 07 | Entering menu input | Any other number | closes app                     | closes app                     | expected |

Other tests

| No | Proposed Test              | Data Entered                    | Expected Result                                           | Actual Result                                             | Comments                                      |
|:--:|----------------------------|---------------------------------|-----------------------------------------------------------|-----------------------------------------------------------|-----------------------------------------------|
| 01 | Creating post              | Any name                        | Accepts name                                              | Accepts caption                                           | expected                                      |
| 02 | Creating post              | Any image                       | Accepts image                                             | Accepts caption                                           | expected                                      |
| 03 | Creating post              | Any message                     | Accepts message                                           | Accepts caption                                           | expected                                      |
| 04 | Creating post              | Any caption                     | Accepts caption                                           | Accepts caption                                           | expected                                      |
| 05 | Post creating post         | -                               | Stores values into a post object                          | Stores values into a post object                          | Object is either a message post or image post |
| 06 | Displaying values (All)    | Any number of posts             | Outputs all posts                                         | Outputs all posts                                         | expected                                      |
| 07 | Displaying values (Author) | Any number of posts             | Outputs all posts which share the same name as the author | Outputs all posts which share the same name as the author | expected                                      |
| 08 | Displaying values (Likes)  | Any number of posts             | Outputs all posts which have likes                        | Outputs all posts which have likes                        | expected                                      |
| 09 | Liking post                | Id of existsing post            | Post likes are increased                                  | Post likes are increased                                  | expected                                      |
| 10 | Liking post                | Random Id(Post does not exists) | Exits method                                              | Exits method                                              | expected                                      |
| 11 | Return to menu             | End of method                   | Should return user to menu                                | Returns user to menu                                      | expected                                      |


## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Add option for comments
2. Add options for unliking 
3. Make text more user friendly
4. Add login for users

