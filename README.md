# Dream-Career-Predictor
Dream Career Predictor

# Project: Dream Career Predictor
# Python Mini Project

print("=" * 40)
print("       DREAM CAREER PREDICTOR")
print("=" * 40)

name = input("Enter your name: ")

print("\nChoose your favorite subject:")
print("1. Mathematics")
print("2. Computer Science")
print("3. Biology")
print("4. Physics")
print("5. Agriculture")

choice = input("\nEnter your choice (1-5): ")

careers = {
    "1": "Engineer, Mathematician or Data Analyst",
    "2": "Software Developer or AI Engineer",
    "3": "Doctor or Biotechnologist",
    "4": "Scientist or Researcher",
    "5": "Agricultural Scientist or Farmer"
}

print("\n" + "=" * 40)
print("       YOUR CAREER REPORT")
print("=" * 40)

if choice in careers:
    print("Student Name:", name)
    print("Your Dream Career:", careers[choice])
    print("\nMessage: Believe in yourself!")
    print("Work hard to achieve your dreams.")
else:
    print("Invalid choice! Please try again.")

print("\nTHANK YOU FOR USING THIS PROGRAM!")
