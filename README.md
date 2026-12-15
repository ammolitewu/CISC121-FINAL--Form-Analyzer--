# CISC121-FINAL: Form-Analyzer
DEMO VIDEO: https://drive.google.com/file/d/1ZNbhHIJrWALjm9x-kIzhPxj53W2AUbxp/view?usp=sharing 

Project Description: 
Form Analyzer is an interactive application that takes in an image of someone doing a squat or RDL and analyzes their form based on their exercise depth goal. It works by using MediaPipe pose landmarks to keep track of the users body, and uses them to calculate the necessary angles for exercise depth, such as at the knees and hip.

Features:
The exercise form analyzer application allows users to drop or upload an image to be analyzed. They have the option between a squat and Romanian deadlift (RDL), as well as the option to select their mobility- beginner for those with smaller range of motion, standard for the average person, and deep mobility. In addition to that, they can also manually adjust the angles in case a user has great knee mobility but poor hip mobility, or other instances like this. After users click analyze form, the application draws over the image with coloured lines and angle labels corresponding to whether the form is good or needs work. It also provides text feedback below, identifying the camera side and measured angles, and compares the measured angles with the thresholds. 

Installations:
The installations needed to run the application are Gradio, to build the interactive web UI, mediapipe to run the Pose Landmarker, cv2 to draw the lines, joint circles, and angle text, and numpy to handle image arrays and compute joint angles. These can all be installed using the line: pip install gradio opencv-python mediapipe numpy

Running the Application: 
To run form analyzer, run the package installation cell first. Then run the main application cell, which will allow you to open the interface and upload an exercise photo. 
