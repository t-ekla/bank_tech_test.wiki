## My Refactor Approach 

After my initial build of the programme, I completed the self-assessment form to meet 'Normal' criteria. 
Now refactoring code. I need to add: 

- More detail to my README about how my programme runs
- Create more classes. Does each class follow a single responsibility principle?
- Make methods as small as possible.
- Document process as I continue.

|| 25 mins || Plan

- Separate code into two classes. 
- Amend tests accordingly.
- Write tests for spec helper to ensure 100% test coverage.

After refactoring I have:
- Split the Bank class into three classes: Bank, Transaction and Statement. 
- Broken methods down, including storing transactions. Instead of doing three things at once in Bank class, the method is passed to the Transaction class, where a timestamp and the formatted numbers are pushed into an array and passed back to the Bank class to store in the Bank's array of total transactions. 
- When the user runs `bank.print_statement`, a new Statement class is initiated, passing in the bank's transaction's history as a parameter. 
- The statement class then prints out the array of transactions as desired by adding a heading to the table and taking the transactions out of an array to make it more reader-friendly.
- Amended the tests accordingly 
- Statement prints out as desired though need to write test for it as the current one is testing for the state, not what it looks like in IRB.
