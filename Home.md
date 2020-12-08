Welcome to the Object-counting-in-image wiki!

This code here[here](https://github.com/spragad/Object-counting-in-image/blob/main/Pipes.py) is used to count the number of objects in a frame.
Here I used the same to count the number of pipes from the given [image](https://github.com/spragad/Object-counting-in-image/blob/main/Task_3.jpeg). It uses OpenCV, an image processing package in python.

Steps:
Importing required packages,
Reading the image,
Convert to greyscale,
Increasing gamma in greyscale,
Equalized Greyscale,
Thresholding to highlight pipe edges,
Clean all noise using dilatation and erosion,
Counting,
Displaying the result and [processed-image](https://github.com/spragad/Object-counting-in-image/blob/main/Processed%20image.png).
_________________________________________________________________________________________________________________________________________________________



