# program-84
# Define the list
numbers = [8, 3, 1, 6, 2, 4, 5, 9]

# Initialize counter
count = 0

# Loop through the list to check for odd numbers
for i in range(len(numbers)):
    if numbers[i] % 2 != 0:
        count += 1

# Print the result
print("The number of odd numbers in the list are:", count)
output
The number of odd numbers in the list are: 4
