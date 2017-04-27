# CS-1 Requirements Specification

## ID: 
CS-1

## Skill Level: 
Beginner - Intermediate

## Effort Required: 
2 Months

## Overview
A simple tool is needed to assist parents in determining which selective school is best for their child. Parents should also be able to gauge the chances of getting into selective schools of their choice. 

## Requirement
Develop a web application to predict selective school choices for parents to use as a guide. 

## Technology
Flask, Python, WTForms, SQLAlchemy, SQLite, Ubilabs geocomplete(Google Maps API), Flask-Bootstrap, Heroku

## Mock Screens

## Use Case
1. User looks up their address (via Google Maps API).
2. User inputs assumed school assessment scores.
3. User then inputs selective exam scores.
4. User then clicks Run button and output will be shown. 
5. User sees the total computed score out of 300.
6. User also sees the list of schools for the computed score as well as a map showing the location of those schools.
7. User can click ‘Try again’ button to start all over again. 

## Inputs
1. Home address
2. School Assessment - English (out of 100)
3. School Assessment - Mathematics (out of 100)
4. Selective Exam Score - English (out of 100)
5. Selective Exam Score - Mathematics (out of 100)
6. Selective Exam Score - General Ability (out of 100)
7. Selective Exam Score - Writing (out of 100)

## Outputs
1. Total computed single Score. 
2. All input fields.
3. List and map of filtered selective schools.

## Computations
Formula to compute the TOTAL SCORE

English = (School_English + (Exam_English * 0.67 + Exam_Writing * 0.33)) / 2
Mathematics = (School_Maths + Exam_Maths) / 2
General Ability = Exam_GA

TOTAL SCORE = English + Mathematics + General Ability

## Data
Below link shows entry scores for each selective school for Year 2016.
https://www.det.nsw.edu.au/media/downloads/about-us/statistics-and-research/key-statistics-and-reports/selectivehs.pdf 