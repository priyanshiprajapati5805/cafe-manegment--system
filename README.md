# cafe-manegment--system
This is my first project on GitHub.
# Define the menu
menu = {
    "Tea": 10,
    "Coffee": 20,
    "Sandwich": 30,
    "Burger": 40
}

# Store orders with customer name
orders = {}

# Function to show menu
def show_menu():
    print("\nMenu:")
    for item, price in menu.items():
        print(f"{item}: ₹{price}")

# Function to take order with quantity
def take_order(name):
    order_list = []
    total = 0
    while True:
        choice = input("Enter item to order (or type 'done' to finish): ")
        if choice.lower() == 'done':
            break
        elif choice in menu:
            try:
                qty = int(input(f"Enter quantity for {choice}: "))
                if qty > 0:
                    order_list.append((choice, qty))
                    total += menu[choice] * qty
                    print(f"{qty} x {choice} added to {name}'s order.")
                else:
                    print("Quantity must be at least 1.")
            except ValueError:
                print("Please enter a valid number.")
        else:
            print("Item not found. Please choose from the menu.")
    orders[name] = {"items": order_list, "total": total}

# Function to cancel order
def cancel_order(name):
    if name in orders:
        confirm = input("Are you sure you want to cancel the order? (yes/no): ")
        if confirm.lower() == 'yes':
            del orders[name]
            print("Order cancelled successfully.")
        else:
            print("Order not cancelled.")
    else:
        print("No order found for this name.")

# Function to change order
def change_order(name):
    if name in orders:
        print("Changing your order...")
        take_order(name)  # Replaces old order with new one
        print("Order updated.")
    else:
        print("No order found for this name.")

# Function to show bill
def show_bill(name):
    if name in orders:
        print(f"\nOrder Summary for {name}:")
        for item, qty in orders[name]["items"]:
            print(f"- {item} x {qty} = ₹{menu[item] * qty}")
        print(f"Your total bill is ₹{orders[name]['total']}")
        print(f"Thank you, {name}! Visit again ")
    else:
        print("No order found for this name.")

#  Main Program
print("Welcome to Priyanshi's Café!")
customer_name = input("Enter your name: ")
show_menu()
take_order(customer_name)

while True:
    print("\nWhat would you like to do next?")
    print("1. Show Bill")
    print("2. Cancel Order")
    print("3. Change Order")
    print("4. Exit")
    option = input("Enter your choice: ")

    if option == '1':
        show_bill(customer_name)
    elif option == '2':
        cancel_order(customer_name)
    elif option == '3':
        change_order(customer_name)
    elif option == '4':
        print("Thank you for visiting Priyanshi's Café!")
        break
    else:
        print("Invalid option. Please try again.") 
