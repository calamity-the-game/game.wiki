![game-logo](https://github.com/calamity-the-game/game/blob/develop/design-assets/logo/PNG/Calamity%20Full.png)

***
# **CALAMITY, The Virus Game**

## Introduction
This is a browser game, open to everyone that wants to learn a lot about viruses. 

## Project Stack
### Server
* Developed in node.js
* Has for the database service, we will use Cloud Firestore from Firebase.
* Backend to be hosted in Firebase Hosting Service from Firebase.

### Client
* Client side in HTML5, CSS and Javascript. Probably node.js will be use too.
* May be needed to use AJAX, Webhook, Websockets or other real time communication between client and server.
* Site to be hosted in Firebase Hosting Service from Firebase.
* Firebase Authentication will be used to give a lot of login possibilities.

## Language
Give support to english and portuguese. More languages may become available in the future.

## Player Register
Player logs in, or selects only one alias, and is assigned a piece of land (you may be able to choose difficulty level) and will have to take care of your population.

## Development Phases
### 1ª Phase
First phase of the project consists in having the minimum features to start play. Implement the game by turns where the player plays day by day. Ending your day, click End Day and move on to the next day with new information and decide actions to take:
* Registration of players
* Play with COVID-19 virus
* Single player game mode
* Having resources in a simple way
* Only 1 map
* Manage buildings

### 2ª Phase
At this stage, we should have more maps and add more strategy to resources. Have different levels of difficulty per map, and think about the player's evolution:
* Add more maps
* Streamline resource management
* Player evolution
* Difficulty levels

### 3ª Phase
Add more viruses to the game. They must be known viruses and they must come with all their characteristics and particularities. Add events that happen unexpectedly and that force the player to make faster decisions:
* Add more viruses
* Add random events

### 4ª Phase
* Add multiplayer mode

## Resources
* Doctors
* Lab Techniques
* Law Enforcement Agents
* Civilians

## Buildings 
Any of the following building resources dependencies may change in the future.
* Schools
     * 5 civilians are needed to create 1 Lab Tech
     * 10 civilians are needed to create 1 Doctor
     * 2 civilians are needed to create 1 Agent
* Hospitals
     * 20 Doctors are needed to create 1 Hospital
* Laboratories
     * 10 Lab Techs are needed to create 1 Laboratory
     * Production:
          * Vaccines
          * Hospital Clothes
          * Ventilators
          * Gloves
          * Disinfectant
          * Masks
* Police Stations
     * 15 Law Enforcement Agents are needed to create a Police Station

It is possible to update the building by always doubling the resources that were needed to reach the current level.

## Parameters
### Country
* Population status:
     * Healthy
     * Suspects
     * Infected
     * Recovered
     * Interned
     * Patients In Intensive Care
     * Deaths
* Population discontent
* Popularity of the country's conductor (will be the player)
* Country treasury
* Events:
     * Revolts
     * People who don't believe what's going on
* Borders State:
     * Open
     * Conditioned
     * Closed
     * It takes 50 policemen to control a border.
* Medical equipment available
     * Ventilators
     * Masks
     * Disinfectants
     * Hospital Clothes
     * Gloves

### Vírus
* Percentage of infectiousness (speed of propagation)
* Percentage of lethality (deaths)
* Percentage of severity (symptoms)
* Incubation period (covid19 is 2 weeks)
* Transmission:
     * Through the air
     * By touch
     * By changing fluids
* Symptoms:
     * Fever
     * Cough
     * Muscle aches
     * Headache
     * Generalised Weakness
     * Breathing difficulty
* Complications:
     * Pneumonia
     * Acute Respiratory Syndrome - ARDS
     * Kidney failure
* Risk factors:
     * Age (The older the risk is)
     * Chronic diseases
     * Diabetes
     * Heart problems
* Genre:
     * Female
     * Male
* Contagion Type:
     * Imported
     * Local Contagion
* Age Group (Ages Affected):
     * 0 - 9
     * 10 - 19
     * 20 - 29
     * 30 - 39
     * 40 - 49
     * 50 - 59
     * 60 - 69
     * 70 - 79
     * 80 - 99
     * 90 >

## Game Objective
Contain the spread of the virus
There is a time limit until there is a vaccine, and you win if you reach 0 without the whole country contaminated
Eliminate the virus completely

## Player Options
(Must vary depending on the state of the player's country)
* Close borders
* Isolate infected
* Investing in doctors
* Investing in laboratories
* Investing in technicians
* Activate different states in the country (state of emergency, disaster, others)
* Isolate suspects from being infected
* Close savings (fully / partially)

***
