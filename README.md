# RehabIris
Smart physiotherapy application

RehabIris is an intelligent, browser-based physiotherapy assistant that provides real-time exercise guidance using AI-powered pose detection. It enables users to perform rehabilitation exercises safely at home with instant feedback and personalized insights.

#Problem

Physiotherapy requires consistent practice and correct posture. However, many patients perform exercises at home without proper supervision. This often leads to incorrect movements, delayed recovery, or further injury. Existing rehabilitation systems are also expensive and not easily accessible.

#Solution

RehabIris solves this problem by providing a real-time, AI-powered rehabilitation system that works directly in the browser. It tracks user movements, analyzes posture, and gives instant corrective feedback while also generating personalized reports and insights.

#Features

1.Real-time pose detection (33 body joints)
2.AI-based posture correction
3.Instant feedback during exercises
4.Progress tracking and analytics
5.Downloadable medical reports
6.Secure authentication and data storage
7.Fully browser-based (no additional hardware required)


#Architecture

User → Webcam → AI Pose Detection → Data Processing → Database → AI Insights → UI Dashboard

##Workflow
1.User logs into the system
2.Webcam captures live movement
AI detects body joints in real time
System analyzes posture and accuracy
Instant feedback is provided
Data is stored for tracking progress
AI generates reports and insights
User views analytics and downloads reports


##Tech Stack
#Frontend

React
TypeScript
Vite

#UI & Styling

Tailwind CSS
Framer Motion
Lucide Icons

#AI & Computer Vision

TensorFlow.js
Pose Detection (33 keypoints tracking)
WebGL acceleration

#Backend

Firebase
Firestore Database
Authentication

#Reporting & Visualization

Recharts
jsPDF & html2canvas
React Markdown


Workflow

RehabIris follows a real-time, intelligent workflow that continuously monitors user movement, analyzes posture, and delivers instant feedback.

1. User Authentication

The user logs into the system using secure authentication. This ensures that all exercise data and progress are safely linked to the user profile.

2. Webcam Activation

Once logged in, the application accesses the device camera (with user permission) to capture live video during exercise sessions.

3. Real-Time Pose Detection

The system uses AI-based pose detection to track 33 key body joints (such as shoulders, elbows, and knees) directly in the browser.

4. Movement Analysis

The detected joint data is processed to calculate angles, alignment, and motion patterns. The system compares these with predefined correct exercise models.

5. Instant Feedback

Based on the analysis, the application provides real-time corrective feedback, helping the user adjust posture immediately and perform exercises safely.

6. Data Storage

All session data, including performance and corrections, is securely stored in the database for future reference and tracking.

7. AI-Based Insight Generation

The stored data is processed to generate meaningful insights, such as posture quality, improvement areas, and exercise performance summaries.

8. Visualization & Reports

The system displays progress using charts and dashboards, and also generates downloadable reports for users or medical professionals.
