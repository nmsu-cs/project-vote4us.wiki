# **User Stories**

this is our user stories page it will include:

Effort Estimation: 1-3 

Elaboration: a short description

Acceptance Test: a short description of how you will validate that this story was successfully implemented

***


## **1: make a waldo finder**

  As a user, I want to use an application to find Waldo either in an image or through video.

  *Effort Estimation:* 3

  *Elaboration:* Users should be able to use an application to find Waldo. To do this, we have to gather a lot of data, annotate that data, and then connect it to a program that will train a model through epochs that can take up to 8 hours

  *Acceptance Test:* Once the model has been trained, we can inspect its output graphs and check to see if it has a good confidence threshold curve, if it does the model will likely work well.

***
## **2: upload a waldo image**

  As a user, I want to be able to upload an image containing Waldo and have Waldo found in the image.

  *Effort Estimation:* 2

  *Elaboration:* Users should have the ability to select an image from their flies and upload it to the program,
   and if there is an object that is above a certain threshold of Waldo percentage, 
   it will select the highest percentage above the threshold, and put a square around the object.

  *Acceptance Test:* upload an image with Waldo alone and see if the program can identify him.

***

## **3: navigate to image page**

  As a user, I want to use the GUI to navigate to the page where I can identify Waldo in an image.

  *Effort Estimation:* 1

  *Elaboration:* Users should be able to use the GUI, likely with a click of a button, to navigate to another page that will show the image that they are going to select. 

  *Acceptance Test:* click the image page button and take you to a new page

***

## **4: Select image to be processed**

  As a user, once on the image page, I want to be able to select an image from my files to be processed in the program

  *Effort Estimation:* 1

  *Elaboration:* Users should be able to select an image once on the appropriate page. This image will then be processed in the ML model, and the processed image will be output to the image page, where users will view the image and have an option to select another image.

  *Acceptance Test:* have a image ran through the model be outputted to the image page after being selected.

***

## **5: detect waldo using live video**

  As a user, I want to be able to detect Waldo in live video using the camera or webcam connected to my computer.

  *Effort Estimation:* 2

  *Elaboration:* Users should have the ability to press a live video button, which would turn on their camera or webcam depending on what they have, and be able to detect objects that look like Waldo, ranging from an actual Where's Waldo book to a real person dressed as Waldo.

  *Acceptance Test:* Turn on the webcam and show it an image of just Waldo. If it identifies it as Waldo, it works correctly. 


***
## **6: navigate to live video page**

  As a user, I want to use the GUI to navigate to the page where I can identify Waldo in an image.

  *Effort Estimation:* 1

  *Elaboration:* Users should be able to use the GUI, likely with a click of a button, to navigate to another page that turns on whatever camera you are using on your computer and runs the Waldo identification through your camera.

  *Acceptance Test:*  click the button and then show the camera something that should be identified as Waldo.


***

**[home](https://github.com/nmsu-cs/project-vote4us/wiki)**