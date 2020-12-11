Welcome to the MQL5ML wiki!

Introduction

  MQL5's Built-in and custom Technical Indicators are tools that's been underrated due to its complexity for a human to monitor as a basis of making trade decisions. But with the use of ML, it can collectively harness, process and monitor to create input for the Trader to execute a decision.

Early Development Stage

  From the main MQL5 Platform, a program will collect historical and present data (HUGE AMOUNTS!) to be forwarded to SQL Server to overcome the limits of Excel sheets. A ML program will pull-out this data and recommend or executes autonomously a trade transaction.

Challenges

  As we all know, ML programs can be easily made using few lines of code! Labor intensive works are under the Data Collection Part thus, most of the program's language are mainly in the SQL side. Estimated initially, this is a hardware demanding project since it will be dealing with floats and multiple tables so, please be cautious.

Short Description of the Database
  MQL5 Technical Indicator require inputs to be executed, and with its enormous numbers, it is integrated on the DB.

struct MqlParam
  {
   ENUM_DATATYPE     type;                    // type of the input parameter, value of ENUM_DATATYPE
   long              integer_value;           // field to store an integer type
   double            double_value;            // field to store a double type
   string            string_value;            // field to store a string type
  };

Source: https://www.mql5.com/en/docs/constants/structures/mqlparam
  
  After pulling out the input records and the Indicator is executed, the data generated will be upload to the DB using multiple tables for each Market and for each Indicator. From there, MLP will supposed take over to do its job.

In Future..

  Since Indicator Data were linked in an organize manner, future developments can make use of the DB to create relations between Technical and Fundamental Market Data.