# Production Logs
## Overview
The primary function of MESS is the creation of production logs, which allow for: 
* Part labeling and tracking
* Logging operators and their assembly processes
* Indication of success/failure for each step in the assembly process, helping with quality and error management

<img width="3024" alt="image" src="https://github.com/user-attachments/assets/7ddafb1b-b084-436f-94f2-93ad98e619ee" />

## Product and Work Instruction Select
Each product is associated with a set of work instructions. Upon selecting a product, the operator must select which set of instructions they are currently working on for their step in the assembly process. More details can be found in the [Product Management](https://github.com/SensitTechnologies/MESS/wiki/Phoebe-Product-Management) page.

## Success/Failure Indicators
Each work instruction step is paired with **success** and **failure** buttons that allow operators to indicate whether the step was completed successfully. If **success** is pushed, the data is saved and stored. If **failure** is pushed, operators are given the option to write a note on what went wrong and the information is saved. 

## Detail and Image Display
Operators are provided the optional ability to display more detailed steps for the assembly process if necessary. Optional image carousels are also provided as visual guidance during assembly.

## Log Submission
Upon submitting a log, the page will refresh and the operator will be able to start a new assembly process without manually navigating to a new log. The data associated with the log (i.e. operator, product, successes and failures) is then stored in the database.

## QR Code Generation
Some submitted logs will generate a QR code to associate with a set of work instructions for traceability purposes.  