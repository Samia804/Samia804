## About me

I completed an MSc in Advanced Computer Science at the University of Kent,
with a background in computer science, psychology, and mathematics.
My research asks how an interactive system should respond when the same
sensory experience feels different to different people.

For my MSc dissertation, I developed AUTI, a simulator for studying adaptive
sensory interactions with synthetic personas. I’m interested in how people
can guide these systems through their own feedback and preferences.

## MSc dissertation

### AUTI — A Co-Adaptive Intelligent Sensory Exposure Simulator for Synthetic ASD Personas

When a sensory interaction becomes difficult, how should an adaptive system decide whether to offer support, reduce the challenge, or suggest another attempt? For my MSc dissertation at the University of Kent, I developed AUTI to investigate this question. I compared how different strategies responded to synthetic personas with different sensory profiles and examined how those choices affected simulated distress and task completion.

**Code availability:** The source repository is private while I prepare this work for publication.

## Selected projects

### [TurtleBot3 Path Planning](https://github.com/Samia804/turtlebot3-astar-path-planning)
For our Cognitive Robotics group project, we compared standard A* with an
enhanced planner that accounts for turning and travel time. We tested both
planners on a TurtleBot3 in a simulated Gazebo maze.

### [REF 2021 Language Analysis](https://github.com/Samia804/ref2021-environment-nlp)
How closely does a computing department’s account of its research environment
align with its university’s? I compared 36 statements from 18 universities
using TF-IDF and sentence embeddings. In this sample, departments that scored
above Kent showed closer alignment with their universities on both measures.

### [Credit Risk Data Analysis](https://github.com/Samia804/credit-risk-data-analysis)

I explored 21,525 loan-applicant records to see how individual characteristics related to repayment difficulties. I used group medians to fill missing income and employment values for 2,174 applicants. Age had the strongest linear association with repayment difficulties among the numeric features I examined, though the correlation was weak (r = −0.070).

### [Predicting Total Charges for Telecom Customers](https://github.com/Samia804/customer-churn-regression)

Can a machine learning model estimate a customer’s total charges more accurately than multiplying their tenure by their monthly bill? I compared that simple formula and a linear regression baseline with a tuned decision tree and a Keras neural network. The models used billing and account details, including contract type, payment method, and churn status. I used five-fold cross-validation during development and evaluated the final predictions on a held-out test set, measuring errors in dollars.

# Excursions — Travel Planning Platform

Excursions connects travelers with tour operators. Travelers can discover trips that match their preferences, send custom travel requests, and book and pay for tours. We built the platform as a four-person team for our undergraduate final-year project at Forman Christian College (2024–2025).

This repository contains the React frontend.

## My contribution

I helped build a working prototype of the AI travel assistant. It used LangChain and OpenAI GPT to turn travelers’ questions into database searches, with FastAPI and MongoDB supporting the backend.

[Team repository](https://github.com/hayeder/Excursions) · [Backend repository](https://github.com/Samia804/excursion_backend)
