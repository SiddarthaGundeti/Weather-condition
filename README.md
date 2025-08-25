# Weather-condition

Input: -50.0

Output: Freezing weather

Question Explanation:

The program is designed to display a customized message based on a given temperature T. The messages are categorically determined based on the range in which the temperature falls. The temperature ranges and corresponding messages are as follows:

Print Freezing weather if T < 0.
Print Very Cold weather if 0 <= T < 10.
Print Cold weather if 10 <= T < 20.
Print Normal if 20 <= T < 30.
Print Hot if 30 <= T < 40.
Print Very Hot if T >= 40.
Logical Approach:

Read Input:
Read the temperature T as a real number.

Determine Temperature Category:
Use a series of if-elif-else conditions to determine the category of T.
Check each condition in the specified order and print the corresponding message.

Output:
The program prints exactly one message, depending on the temperature range in which T falls.

Example for Clarity:

If the input T is -50.0:
Since -50.0 is less than 0, it falls into the Freezing weather category.
The output will be:Freezing weather
