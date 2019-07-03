I spent the first hour reading the criteria, setting up the testing environment and starting on the README. I started with writing the simplest tests - depositing and withdrawing - and after they passed, I added in the timestamp. 

I used the gem Timecop to freeze the time according to the criteria but in hindsight I took the criteria too literally. I didn't need to save the dates in my tests to be exactly what was written. I also went back to planning and drew the table out clearly as I realised I had initially missed the differentiation between the Debit and Credit columns. 

Date | Credit | Debit | Balance
 ---- | ------ | ----- | ------
14/01/2012 |  | 500.00 | 2500.00
13/01/2012 | 2000.00 |  | 3000.00
10/01/2012 | 1000.00 |   | 1000.00