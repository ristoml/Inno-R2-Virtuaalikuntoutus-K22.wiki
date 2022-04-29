Welcome to the Inno-R2-Virtuaalikuntoutus-K22 wiki!

## The project objectives

The aim of this project was to explore whether, instead of a large motion laboratory, a body movement could be analyzed using lighter and more accessible methods, for example by streaming the motion while using a web camera of a mobile phone or other portable device and visualize the results of the movement to the same device just right after finishing the exercise.

## How the Web App works

In this project, we focused on one body movement, which is to stream of a movement of a single foot squat in a structured way. The instructions for the exercise are offered at the Info page of the App. <br>

After streaming the exercise of one or a few single foot squats, the App asks the name of the person to be examined and analyzes the coordinates of the knee angle, which are captured during the stream, and generated and calculated from the squat(s) by the App. <br>

After streaming the exercise, the user receives visual feedback from the App in a form of a graph and a data table. The App stores the data in a database and the data can be downloaded as a CSV file for a further use.<br>

The App is responsive, and can be used in different browsers, including a mobile phone and other mobile devices.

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

## About the team and the reference environment

The team was formed by four bachelor students of the study field of the Information and Communication Technology at the Metropolia University of Applied Sciences. The project was carried out as an Innovation Project, which is an obligatory course in the study curricula. The project was executed as a request by the Higher Education Network of Remote and Virtual Technologies in Rehabilitation referred in Finnish as “Virtuaalikuntoutusverkosto”.

More information about the network: <br>

> <https://projects.tuni.fi/virtuaalikuntoutusverkosto/in-english/>



