# Protein Consumption Calculation

This application calculates total amount of protein an individual consumes daily. Users input the foods they have consumed, and the system calculates the total amount of protein intake against a personalized daily goal.

## Application description

First the user is asked to enter his/her weight so that the system can calculate how much protein per day is required.
User enters food and amount of food consumed in grams. If the food is present in the database, the amount of protein intake is calculated. If the food is new it is automatically added to the database for future use.

## Code structure

The application is coded in python and uses the pandas library to manage the food database.
1. The code starts by loading the 'FOOD_DATABASE' from external file named "Protein_content.csv".
2. The 'calculate_protein_goal' function uses the user's weight to determine daily goal of protein consumption.
3. The user inputs the food consumed and amount of food using Python's build-in input function.
4. If the food is new, the user provides the protein content, and the item in added as a new row to the pandas DataFrame. Uderlying CSV file is automatically updated.
5. A 'while loop' is used to prompt the user for new food entries.
6. After each food entry, the calculated protein amount is added to the total. The system prints the current total consumption and assesses if the daily goal was met.

## Installation & Requirements
* Python 3.14.0
* pandas library

## Usage
1. Save the script as 'Protein tracker.ipynb' and the CSV file as Protein_content.csv in a single directory.
2. Open the directory with saved script and CSV file in VSC and run the script.

## Open questions
* Daily protein goal is calculated using user's weight and static multiplier of 1.6 g/kg body weight (representing an active person). This feature could be improved by allowing the user to set the multiplier or choose from preset options:
    1. Sedentary person
    2. Active person
    3. Strength athlete/body builder
* Record the amount consumed in the separate database so the user could trace the consumption over time.
* Offer data analysis and visual representations (graphs) using the recorded consumption history.