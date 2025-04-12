## Work Instruction Import

### Important Information
* There is no way to manually **delete** a Work Instruction once it has been used in the Production process. Essentially meaning once a Production Log has been created using this Work Instruction you can no longer delete the Instruction through the Phoebe interface. This is done on purpose to preserve the integrity of the data. **However if there is ever a reason to delete a Work Instruction that has been used in the Production Process, you will have to dump the SQL database and delete the data manually**
* When you alter a Work Instruction you are creating a **copy** of that Instruction to preserve data integrity
***

#### Work Instruction Structure
The Work Instruction within MESS has the following structure:

* **ID**: Generated automatically by the database provider.
* **Title**: The Title of the WorkInstruction.
* **Version**: The Version. Commonly used to differentiate between altered types of Work Instructions.
* **IsActive**: Boolean value dictates whether or not a Work Instruction is available to Operators.
* **PartsRequired**: Boolean value dictates whether or not Parts are required. (Import related)
* **Nodes**: A List of Nodes, currently can only be a PartNode, or a Step and is used for ordering the Instruction dynamically.
* **Products**: A List of associated Products.


***
#### Fields
Currently Technicians are able to edit the following fields:
* Title
* Version
* Action Order

***
#### Known Limitations
* Currently there is no way to manually create a Work Instruction without first importing one via an Excel spreadsheet (.XLSX).


***