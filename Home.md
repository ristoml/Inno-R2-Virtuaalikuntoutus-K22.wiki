Welcome to the Inno-R2-Virtuaalikuntoutus-K22 wiki!

## Project objectives

The aim of this project was to explore whether, instead of a large motion laboratory, a body movement could be analysed using lighter and more accessible methods. 
More specifically, we we're asked to create an application using Google's Mediapipe, that analyses a test subject's performance of a single leg squat and stores the recorded information into a database.

Single leg squat is used to evaluate the strength of test subject's leg and core muscles and general body control. Instructions on how to perform this exercise can be found online.

This application is not of a medical grade.

## How the Web App works

The application captures motion data from the device's video feed using Google's Mediapipe-framework.<br> 
On this captured data - which is mainly coordinates - a formula is used to calculate the test subject's knee angle.<br>
From this processed data a visual representation is created and displayed to user.<br>
There is an option to save the performed squat exercises with the test subject's name into a database.<br> 
This data can also be exported in CSV-format to external programs for further analysing.<br>

The App is responsive, and can be used in different browsers, including a mobile phone and other mobile devices.

More detailed information on how this application works can be found at <https://github.com/ristoml/Inno-R2-Virtuaalikuntoutus-K22/wiki/How-it-Works>

## Technical References

Based on previous testing, Google's MediaPipe framework, and specially it's ML solution MediaPipe Pose, was selected as a base of our App. <br>

> <https://google.github.io/mediapipe/> <br>
> <https://google.github.io/mediapipe/solutions/pose.html> <br>

For more accessible use of MediaPipe,  we created a React Web App. <br>

> <https://reactjs.org/><br>

> <https://nodejs.org/en/> <br>

Visual graphs are created by using Recharts. <br>

> <https://recharts.org/en-US/> <br>

The database is in mongoDB. <br>

> <https://www.mongodb.com/><br>

## Team and the reference environment

The team was formed by four bachelor students of the study field of the Information and Communication Technology at the Metropolia University of Applied Sciences. The project was carried out as an Innovation Project, which is an obligatory course in the study curricula. The project was executed as a request by the Higher Education Network of Remote and Virtual Technologies in Rehabilitation referred in Finnish as “Virtuaalikuntoutusverkosto”.

More information about the network: <br>

> <https://projects.tuni.fi/virtuaalikuntoutusverkosto/in-english/>



