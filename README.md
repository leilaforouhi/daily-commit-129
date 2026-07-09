def get_even_numbers(numbers):
    return [number for number in numbers if number % 2 == 0]

if __name__ == "__main__":
    values = [3, 8, 12, 15, 20, 27, 30]

    print(f"Numbers: {values}")
    print(f"Even numbers: {get_even_numbers(values)}")
