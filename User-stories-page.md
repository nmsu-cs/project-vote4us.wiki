# **User Stories**

Effort Estimation: 1-10 (from cook's page)

**1: make a waldo finder**

  As a user, I want to use an application to find Waldo either in an image or through video.

  *Effort Estimation:* 10

  *Elaboration:* Users should be able to use an application to find Waldo. To do this, we have to gather a lot of data, annotate that data, and then connect it to a program that will train a model through epochs that can take up to 8 hours

  *Acceptance Test:* Once the model has been trained, we can inspect its output graphs and check to see if it has a good confidence threshold curve, if it does the model will likely work well.

***
**2: upload a waldo image**

  As a user, I want to be able to upload an image containing Waldo and have Waldo found in the image.

  *Effort Estimation:* 8

  *Elaboration:* Users should have the ability to select an image from their flies and upload it to the program,
   and if there is an object that is above a certain threshold of Waldo percentage, 
   it will select the highest percentage above the threshold, and put a square around the object.

  *Acceptance Test:* upload an image with Waldo alone and see if the program can identify him.

***
**3: detect waldo using live video**

  As a user, I want to be able to detect Waldo in live video using the camera or webcam connected to my computer.

  *Effort Estimation:* 7

  *Elaboration:* Users should have the ability to press a live video button, which would turn on their camera or webcam depending on what they have, and be able to detect objects that look like Waldo, ranging from an actual Where's Waldo book to a real person dressed as Waldo.

  *Acceptance Test:* Turn on the webcam and show it an image of just Waldo. If it identifies it as Waldo, it works correctly. 


***

