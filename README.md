# Price-discount-calculation
#.Create a function named calculate_discount(price, discount_percent)
def calculate_discount(price, discount_percent):
    # If discount is 20% or higher, apply the discount
    if discount_percent >= 20:
        final_price = price - (price * discount_percent / 100)
    else:
        # Otherwise, return the original price
        final_price = price
    return final_price

#. Prompt user for original price and discount percentage
try:
    price = float(input("Enter the original price: "))
    discount_percent = float(input("Enter the discount percentage: "))

    # Calculate final price using the function
    final_price = calculate_discount(price, discount_percent)

    # Print the result
    if discount_percent >= 20:
        print(f"Discount applied! The final price is: {final_price}")
    else:
        print(f"No discount applied. The price remains: {final_price}")

except ValueError:
    print("Please enter valid numbers for price and discount.")
