import random

def buy_in():
    cash_out = 0
    price = 50
    
    while True:
        gain = random.randint(-5,5)

        price += gain

        response = input(f"The price is now {price}. Do you want to cash out? Y/N ")
        
        if response == "Y":
            print(f"You cashed out at {price}")
            cash_out += 1
            break


def day_trading():
    price = 50
    response = input("Do you want to buy in? Y/N ")

    gain = random.randint(-5,5)

    if response == "Y":
        buy_in()
    elif response == "N":
        price += gain
        print(f"The price is now {price}")
        response1 = input("Do you want to buy in now? Y/N ")

        if response1 == "Y":
            buy_in()
        else:
            print("Please enter valid response")
    else:
        print("Please enter valid response")

day_trading()
