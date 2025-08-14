## Overview
The primary function of MESS is the creation of production logs, which allow for: 
* Part labeling and tracking
* Logging operators and their assembly processes
* Indication of success/failure for each step in the assembly process, helping with quality and error management

<img width="3024" alt="image" src="https://github.com/user-attachments/assets/7ddafb1b-b084-436f-94f2-93ad98e619ee" />

## Product and Work Instruction Select
Each product is associated with a set of work instructions. Upon selecting a product, the operator must select which set of instructions they are currently working on for their step in the assembly process. More details can be found in the [Product Management](https://github.com/SensitTechnologies/MESS/wiki/Product-Management) page.

## Batch Mode

Batch Mode allows operators to complete and log **multiple units of the same product** in a single production run without needing to reset or reselect products and work instructions for each unit.

<img width="3024" alt="image" src="https://github.com/user-attachments/assets/43879bf0-64c8-47c4-a8e9-5698619f0fac" />

When Batch Mode is enabled:

* **Single Setup, Multiple Logs** – The operator selects the product and work instructions once, then proceeds to record results for each unit in sequence.
* **Automatic Log Creation** – After recording the success/failure for one unit, the system automatically advances to the next without returning to the product selection screen.
* **Consistent Context** – Operator, product, and work instruction details remain locked in until the batch is finished, ensuring data consistency.
* **Batch Summary** – At the end of the run, the operator can review all units’ results before final submission.

Batch Mode improves efficiency when producing high volumes of the same item, reducing navigation steps and minimizing setup time between logs.

## Success/Failure Indicators
Each work instruction step is paired with **success** and **failure** buttons that allow operators to indicate whether the step was completed successfully. If **success** is pushed, the data is saved and stored. If **failure** is pushed, operators are given the option to write a note on what went wrong and the information is saved. 

## Detail and Image Display
Operators are provided the optional ability to display more detailed steps for the assembly process if necessary. Optional image carousels are also provided as visual guidance during assembly.

## Log Submission
Upon submitting a log, the page will refresh and the operator will be able to start a new assembly process without manually navigating to a new log. The data associated with the log (i.e. operator, product, successes and failures) is then stored in the database.

## QR Code Generation
Some submitted logs will generate a QR code to associate with a set of work instructions for traceability purposes.  