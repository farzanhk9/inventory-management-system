class Inventory:
    def __init__(self):
        self.items = {}

    def add_item(self, item_name, quantity):
        """Add items to the inventory."""
        if item_name in self.items:
            self.items[item_name] += quantity
        else:
            self.items[item_name] = quantity
        print(f"Added {quantity} of {item_name} to inventory.")

    def remove_item(self, item_name, quantity):
        """Remove items from the inventory."""
        if item_name in self.items and self.items[item_name] >= quantity:
            self.items[item_name] -= quantity
            print(f"Removed {quantity} of {item_name} from inventory.")
        else:
            print(f"Not enough {item_name} in inventory to remove {quantity}.")

    def check_inventory(self):
        """Display the current inventory."""
        if not self.items:
            print("Inventory is empty.")
        else:
            print("\nCurrent inventory:")
            for item_name, quantity in self.items.items():
                print(f"{item_name}: {quantity} units")

# Main Program
inventory = Inventory()

# Add items to inventory
inventory.add_item("Laptop", 10)
inventory.add_item("Phone", 25)

# Check current inventory
inventory.check_inventory()

# Remove items from inventory
inventory.remove_item("Phone", 5)
inventory.remove_item("Laptop", 3)

# Check updated inventory
inventory.check_inventory()

