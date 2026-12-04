import math


def circle_area():
    try:
        radius = float(input("Enter the radius: "))
        if radius < 0:
            print("Radius cannot be negative.")
            return

        area = math.pi * radius ** 2
        print(f"Area: {area:.2f}")
    except ValueError:
        print("Please enter a valid number.")


def even_or_odd():
    try:
        number = int(input("Enter an integer: "))
        if number % 2 == 0:
            print(f"{number} is even.")
        else:
            print(f"{number} is odd.")
    except ValueError:
        print("Please enter a whole number.")


def factorial(number):
    if number == 0:
        return 1
    return number * factorial(number - 1)


def show_factorial():
    try:
        number = int(input("Enter a non-negative integer: "))
        if number < 0:
            print("The number cannot be negative.")
            return

        print(f"{number}! = {factorial(number)}")
    except ValueError:
        print("Please enter a whole number.")


def count_vowels_and_consonants():
    text = input("Enter some text: ")
    vowels = "aeiou"
    vowel_count = 0
    consonant_count = 0

    for character in text.lower():
        if character.isalpha():
            if character in vowels:
                vowel_count += 1
            else:
                consonant_count += 1

    print(f"Vowels: {vowel_count}")
    print(f"Consonants: {consonant_count}")


def show_fibonacci():
    try:
        terms = int(input("How many terms? "))
        if terms <= 0:
            print("Please enter a positive number.")
            return

        sequence = []
        first, second = 0, 1

        for _ in range(terms):
            sequence.append(first)
            first, second = second, first + second

        print("Fibonacci:", ", ".join(map(str, sequence)))
    except ValueError:
        print("Please enter a whole number.")


def main():
    while True:
        print("\nPython Basics Toolkit")
        print("1. Circle area")
        print("2. Even or odd")
        print("3. Factorial")
        print("4. Count vowels and consonants")
        print("5. Fibonacci sequence")
        print("6. Quit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            circle_area()
        elif choice == "2":
            even_or_odd()
        elif choice == "3":
            show_factorial()
        elif choice == "4":
            count_vowels_and_consonants()
        elif choice == "5":
            show_fibonacci()
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Please choose a number from 1 to 6.")


if __name__ == "__main__":
    main()
