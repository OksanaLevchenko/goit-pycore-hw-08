# goit-pycore-hw-08

This is my homework for Topic 12.  
The program is a simple assistant bot with an address book.

## What the program can do

- add contacts
- change phone numbers
- show phone numbers
- add birthday
- show birthday
- show upcoming birthdays
- show all contacts

## Data saving

The program saves all contacts to a file using **pickle**.  
When the program starts again, it loads the saved data from the file.

So the address book is not lost after closing the program.

## How to run the program

Run the file:

```

python main.py

```

## Example commands

```

hello
add Anna 0671234567
phone Anna
add-birthday Anna 10.10.2000
show-birthday Anna
all
birthdays
exit

```

Command **exit** saves the address book and closes the program.
```
