Welcome to the Java-Basics-CO452 wiki!
# CW1 Assessment: Testing by Student Name

## Introduction

For this assignment we were tasked with creating a program that would emulate/ function as a music app. I did this using visual studio code

## Song List App
 
This app should be created with the ability to store a list of songs and categorized each song by its name, author/ artist and times played.
  
## Main Features
This music app has the following features:
1. You can add a new song to the song list.
2. You can remove songs from the list of songs.
3. You can view a list of all the songs stored.
4. You can also print a list of songs that have over a certain amount of times played.

## Testing
Insert sufficient screen shots to illustrate that all the features work.

### Main Menu
![Main Menu Screenshot](https://github.com/DanielMahoney23/Java-Basics-CO452/blob/main/images/image_2022-11-05_213309130.png)

### Main Menu Print All Songs
![Print All Songs Screenshot](https://github.com/DanielMahoney23/Java-Basics-CO452/blob/main/images/image_2022-11-05_213457397.png)

### Add Song
![Add Song Screenshot](https://github.com/DanielMahoney23/Java-Basics-CO452/blob/main/images/image_2022-11-05_214215747.png)

### Delete Song
![Delete Song Screenshot](https://github.com/DanielMahoney23/Java-Basics-CO452/blob/main/images/image_2022-11-05_214633644.png)

### Print Top Songs
![Print Top Songs Screenshot](https://github.com/DanielMahoney23/Java-Basics-CO452/blob/main/images/image_2022-11-05_214809010.png)

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1. Add song | Add Song Called | Add Song called | works |
| Menu Choice | choice = 2. Delete song | Delete Song Called | Delete Song called | works |
| Menu Choice | choice = 3. Print song | Print Song Called | Print All called | works |
| Menu Choice | choice = 4. print top songs | Print top songs Called | Print Pops called | works |
| Menu Choice | choice = 5 | Quit App | Quit App | works |
| Menu Choice | choice = 0 | Error Message | Void | Shows Menu |
| Menu Choice | choice = 6 | Error Message | Void | Shows Menu |
| Menu Choice | choice = "one" | Error Message | Void | Shows Menu |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | songname="title"<br/>artist="artist"<br/>played=100000 | Song added | Song added | ok |

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Delete Song | song = confirmdelete | Song with song title removed | song removed | ok |
| Delete Song | song = 402 | no song is removed | void | ok |

### Black Box Tests on Print Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | all Songs Printed | all songs printed  | ok |
| Print Top Songs | plays = 10,000,000 | 9 Songs Printed | 9  |   |
| Print Top Songs | plays = 0 | 10 Songs Printed |  10 songs printed | ok  |
| Print Top Songs | plays = 50,000,000 | 6 Songs Printed | 6 songs printed  | ok  |

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1. An improvement would be to create a way for the songs to be identified by ID within the app.
2. An improvement would be to have a top 5 list for songs.
3. An extension would be to add a add a yes or no question to whether you want to delete the song.
4. A limitation is that the app doesn't save songs that were deleted into a history so that you can add it back easily or go through songs you previously deleted.
5. Another improvement would be adding an array for songs deleted so that you don't have to redo the song in your code. 
