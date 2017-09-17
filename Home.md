# Sales Processing App

## The problem
Implement a small message processing application that satisfies the below requirements for processing sales notification messages. You should assume that an external company will be sending you the input messages, but for the purposes of this exercise you are free to define the interfaces.
Processing requirements
 All sales must be recorded
 All messages must be processed
 After every 10th message received your application should log a report detailing the number
of sales of each product and their total value.
 After 50 messages your application should log that it is pausing, stop accepting new
messages and log a report of the adjustments that have been made to each sale type while the application was running.
Sales and Messages
 A sale has a product type field and a value – you should choose sensible types for these.
 Any number of different product types can be expected. There is no fixed set.
 A message notifying you of a sale could be one of the following types
o Message Type 1 – contains the details of 1 sale E.g apple at 10p
o Message Type 2 – contains the details of a sale and the number of occurrences of
that sale. E.g 20 sales of apples at 10p each.
o Message Type 3 – contains the details of a sale and an adjustment operation to be
applied to all stored sales of this product type. Operations can be add, subtract, or multiply e.g Add 20p apples would instruct your application to add 20p to each sale of apples you have recorded.

## Solution:
The application consumes sales notification messages using file handler. I have chosen file listener because it does not require any external libraries like REST or SOAP interfaces. Also the legacy applications which cannot make REST or SOAP calls can create files and drop it in file location. Also the consuming application can process the message asynchronously and throttle the message consumption based on the memory.  A folder location is monitored where the external companies can drop sales notification files. Each file can have a single sales information or multiple sales information. The applications reads the content in the file and determines the type of message and will process the sale and saves it in-memory. As per the requirement after every 10th message a sales summary report is logged on the console and after 50th message, the application logs and stops. No external API's are used and all the features provided by Java (1.8) are used.

### Technologies used:
1. Java 8
2. Maven

**The main file for execution is:**
com.sales.model.SalesProcessingFileListener.java
This has a main method using which the application can be run.

### Working
1. The application listens to a file share location. This needs to be configured in SalesProcessingFileListener.java file with variable name: filePath. Once the filepath is configured the java class can be run.
2. The application waits for  any new files to be added to the location. It is currently configured for receiving only new files and any existing files before the application started will not be read.
3. The 3 message types allowed are:
* Message Type 1: which takes sales notification for a single product. E.g data: apple at 10p. This saves one apple at 10p.
* Message Type 2: this takes multiple product numbers of same type. E.g: 20 sales of apples at 10p each.
* Message Type 3: this is used for adjustment. E.g.: Add 20p apples
4. The application determines the type of message and adds it to an internal HashMap which saves each transaction.
5. After every 10th transaction, a log is generated on the system output.
6. After 50th transaction, the application logs the report and exists.

## Testing output:
### For every 10 transaction:
* 10 sales notification:

Sales Report 

|Product		|Quantity		|Value	|

-------------------------------------------

|banana		|21		|2.1	|

|apple		|43		|16.9	|

|cherrie		|20		|2.0	|

-------------------------------------------
End

### After 50 transactions:

* Application reached 50 messages and cannot process further.

Sales Report

|Product		|Quantity		|Value	|

-------------------------------------------

|banana		|63		|6.93	|

|orange		|42		|4.2	|

|apple		|109		|51.5	|

|cherry		|2		|0.2	|

|strawberrie		|10		|0.1	|

|pineapple		|42		|6.72	|

|Watermelon		|1		|0.2	|

|strawberry		|1		|0.05	|

|cherrie		|40		|2.0	|

|grape		|2		|0.3	|

|watermelon		|25		|5.0	|

|grapes		|1		|0.15	|

-------------------------------------------
End

**There is test data attached to the project in the file testData.txt if required.**