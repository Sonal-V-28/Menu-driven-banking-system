accounts = {} 

while True:
    print("\n1. Create Account")
    print("2. Check Balance")
    print("3. Deposit Money")
    print("4. Withdraw Money")
    print("5. Exit")
    
    choice = int(input("Enter your choice: "))

    if choice == 1:
        name = input("Enter Full Name: ")
        acc_no = int(input("Create a Bank Account Number: "))
        pin = input("Set a 6-digit PIN: ")
        balance = 0
        accounts[acc_no] = {"name": name, "pin": pin, "balance": balance}
        print("Account Created Successfully")

    elif choice == 2:
        acc_no = int(input("Enter Account Number: "))
        pin = input("Enter PIN: ")
        if acc_no in accounts and accounts[acc_no]["pin"] == pin:
            print(f" Current Balance: {accounts[acc_no]['balance']}")
        else:
            print(" Invalid account number or PIN!")

    elif choice == 3:
        acc_no = int(input("Enter Account Number: "))
        pin = input("Enter PIN: ")
        if acc_no in accounts and accounts[acc_no]["pin"] == pin:
            deposit = int(input("Enter Amount to Deposit: "))
            accounts[acc_no]["balance"] += deposit
            print(" Deposit Successful")
        else:
            print(" Invalid account number or PIN")

    elif choice == 4:
        acc_no = int(input("Enter Account Number: "))
        pin = input("Enter PIN: ")
        if acc_no in accounts and accounts[acc_no]["pin"] == pin:
            withdraw = int(input("Enter Amount to Withdraw: "))
            if withdraw <= accounts[acc_no]["balance"]:
                accounts[acc_no]["balance"] -= withdraw
                print(" Withdrawal Successful")
            else:
                print(" Insufficient Balance")
        else:
            print(" Invalid account number or PIN")

    elif choice == 5:
        print(" Thank you for using the banking system")
        break

    else:
        print("Invalid Choice! Please try again.")
