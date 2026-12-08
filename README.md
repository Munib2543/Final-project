[Football Training Tracker.py](https://github.com/user-attachments/files/36019318/Football.Training.Tracker.py)

import json
import os
from datetime import date

FILE_NAME = "football_data.json"


# Load saved information
def load_data():
    if os.path.exists(FILE_NAME): 
        with open(FILE_NAME, "r") as file:
            return json.load(file)

    return {
        "weights": [],
        "workouts": [],
        "goals": []
    }


# Save information
def save_data(data):
    with open(FILE_NAME, "w") as file:
        json.dump(data, file, indent=4)


# Record body weight
def record_weight(data):
    weight = float(input("Enter your body weight (lbs): "))

    entry = {
        "date": str(date.today()),
        "weight": weight
    }

    data["weights"].append(entry)
    save_data(data)

    print("Body weight saved successfully!")


# Record a workout
def record_workout(data):
    exercise = input("Enter exercise name: ")
    sets = int(input("Enter number of sets: "))
    reps = int(input("Enter number of reps: "))
    weight = float(input("Enter weight lifted (lbs): "))

    workout = {
        "date": str(date.today()),
        "exercise": exercise,
        "sets": sets,
        "reps": reps,
        "weight": weight
    }

    data["workouts"].append(workout)
    save_data(data)

    print("Workout saved successfully!")


# Set fitness goals
def set_goal(data):
    goal = input("Enter your fitness goal: ")

    data["goals"].append(goal)
    save_data(data)

    print("Goal saved successfully!")


# View workout history
def view_workouts(data):
    print("\n====== WORKOUT HISTORY ======")

    if not data["workouts"]:
        print("No workouts recorded yet.")
        return

    for workout in data["workouts"]:
        print("\nDate:", workout["date"])
        print("Exercise:", workout["exercise"])
        print("Sets:", workout["sets"])
        print("Reps:", workout["reps"])
        print("Weight:", workout["weight"], "lbs")


# Track strength improvements
def track_strength(data):
    exercise = input("Enter exercise to track: ").lower()

    records = [
        workout for workout in data["workouts"]
        if workout["exercise"].lower() == exercise
    ]

    if len(records) == 0:
        print("No records found for that exercise.")
        return

    print("\n====== STRENGTH PROGRESS ======")

    for record in records:
        print(
            record["date"],
            "-",
            record["weight"],
            "lbs"
        )

    highest = max(record["weight"] for record in records)

    print("\nYour highest recorded weight:", highest, "lbs")


# View body weight progress
def view_weight(data):
    print("\n====== BODY WEIGHT HISTORY ======")

    if not data["weights"]:
        print("No body weight records yet.")
        return

    for entry in data["weights"]:
        print(entry["date"], "-", entry["weight"], "lbs")


# View fitness goals
def view_goals(data):
    print("\n====== FITNESS GOALS ======")

    if not data["goals"]:
        print("No goals added yet.")
        return

    for number, goal in enumerate(data["goals"], start=1):
        print(number, ".", goal)


# Main program
def main():
    data = load_data()

    while True:
        print("\n================================")
        print("     FOOTBALL TRAINING TRACKER")
        print("================================")
        print("1. Record Body Weight")
        print("2. Record Workout")
        print("3. Set Fitness Goal")
        print("4. View Workout History")
        print("5. Track Strength Progress")
        print("6. View Body Weight Progress")
        print("7. View Fitness Goals")
        print("8. Exit")

        choice = input("\nChoose an option: ")

        if choice == "1":
            record_weight(data)

        elif choice == "2":
            record_workout(data)

        elif choice == "3":
            set_goal(data)

        elif choice == "4":
            view_workouts(data)

        elif choice == "5":
            track_strength(data)

        elif choice == "6":
            view_weight(data)

        elif choice == "7":
            view_goals(data)

        elif choice == "8":
            print("Thank you for using Football Training Tracker!")
            break

        else:
            print("Invalid choice. Please try again.")


# Start the program
main()
