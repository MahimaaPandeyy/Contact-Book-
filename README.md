# Contact-Book-
# This Contact Book App in Python allows users to add, update, delete, search, and display contacts using dictionary, tuple, and string. Names are stored as dictionary keys, while phone nümbers and emails are stored as tuples..

contacts = {}

while True :
    print("====== CONTACT BOOK ======")
    print("1. Add Contact")
    print("2. Update Contact")
    print("3. Delete Contact")
    print("4. Search Contact")
    print("5. Display All Contacts")

    choice = input("Enter Your Choice (1-6): ")

    if choice == '1':
        name = input("Enter Name: ")
        phone = input("Enter Phone Number: ")
        
        contacts[name] = (phone)   
        print("Contact Added Successfully!")

    elif choice == '2':
        name = input("Enter Name to Update: ")

        if name in contacts:
            phone = input("Enter New Phone Number: ")
            contacts[name] = (phone)
            print("Contact Updated Successfully!")
        else:
            print("Contact Not Found!")

    elif choice == '3':
        name = input("Enter Name to Delete: ")

        if name in contacts:
            del contacts[name]
            print("Contact Deleted Successfully!")
        else:
            print("Contact Not Found!")

    elif choice == '4':
        name = input("Enter Name to Search: ")

        if name in contacts:
            print("Contact Found!")
            print("Phone:", contacts[name][0])
            print()
        else:
            print("Contact Not Found!")

    elif choice == '5':
        if contacts:
            print("All Contacts:")
            for name, details in contacts.items():
                print("Name:", name)
                print("Phone:", details[0])
                print("-------------------")
        else:
            print("No Contacts Available!")

