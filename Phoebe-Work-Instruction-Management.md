# Phoebe Work Instruction Management Page
## Overview
One part of Phoebe is the **Work Instruction Management** page. It is used for...
* Creating new and updating existing part and step nodes for existing instructions
* Duplicating and saving existing instructions from the database
* Import and Export existing instructions
* Version history menu within the menu bar

Below is a screenshot of the Phoebe **Work Instruction Management** page.

<img width="3024" alt="image" src="https://github.com/user-attachments/assets/20597a94-7359-4890-8905-228ee8bb4af8" />

## Creating new and updating existing part and step nodes for existing instructions


## Duplicating and saving existing instructions from the database


## Import and Export existing instructions


## Version history menu within the menu bar


# Work Instruction Export (Download)

### Overview
Below is a screenshot of the Phoebe **Work Instruction Export** Dialog Box.

<img width="1662" alt="image" src="https://github.com/user-attachments/assets/265ab24c-e122-479e-89a7-251952e87afc" />

NOTE: As of 4/14/2025 the following elements of the Work Instruction are not supported:
* Rich-Text (Colors, Bold, Italic, Hyperlinks, etc.)
* Images/media

#### Current Capabilities
Export can currently export a single Work Instruction in the xlsx format. It follows the same formatting rules as the Import section, but currently only outputs plain text.

# Work Instruction Import

### Important Information
* There is no way to manually **delete** a Work Instruction once it has been used in the Production process. Essentially meaning once a Production Log has been created using this Work Instruction you can no longer delete the Instruction through the Phoebe interface. This is done on purpose to preserve the integrity of the data. **However if there is ever a reason to delete a Work Instruction that has been used in the Production Process, you will have to dump the SQL database and delete the data manually**
* When you alter a Work Instruction you are creating a **copy** of that Instruction to preserve data integrity
***
### Overview
Below is a screenshot of the Phoebe **Work Instruction Import** Dialog Box.

<img width="3024" alt="image" src="https://github.com/user-attachments/assets/27fda490-5d3f-407e-b031-18c6b0ece76c" />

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
#### Work Instruction "Actions" Information
The "Actions" of a Work Instruction are items that contain some form of content for the Operator to view. Currently MESS supports 2 Actions, the **Step** and the **Part**.

##### Step
A Step in MESS is the primary Action that contains both Primary and Secondary content in text format. It also has **Failure/Success** buttons to indicate the status of a Step. Note: These values are saved within the database. If an Operator were to select either Success or Failure, deselect that option and select again, the most recent time value is recorded.

##### Primary Content
A Step contains _Primary content_ which is **always** shown to the Operator.

##### Secondary Content (Optional)
A Step also contains Secondary or sometimes referred to as _Optional_ content. This section has the ability to be hidden by the Operator through a button on the Production Log creation page (Expand/Collapse).

Note: Both Primary and Secondary content can contain _text, images, hyperlinks_, and _rich-text._

##### Operator Choices
The Step contains a Failure/Success button set.

##### Part
A _Part_ Action contains a list of Part objects that the Operator can input Serial Numbers into for further data collection.

***
#### Fields
Currently Technicians are able to edit the following fields:
* Title
* Version
* Action Order

***

#### Colors
Currently MESS will not apply any CSS color attribute if the color is deemed to be **Black**. This is done since there have been scenarios where a cell will only have bold or italics applied, yet it has an arbitrary color value applied. This then disables dark/light mode for that cell in particular.

***
#### How to Create a Work Instruction Spreadsheet for Import
Navigate to the [sample work instruction spreadsheet folder](https://github.com/SensitTechnologies/MESS/tree/main/MESS/MESS.Data/TestData/WorkInstructions) located within the MESS repository. There, you will find sample spreadsheets you can edit using any XLSX compatible spreadsheet editor to create your own work instructions for import within Phoebe. It is important to remember that **pictures must be placed in one of the two media columns, not over them**. This means **you should be able to freely drag around the image** The only requirement is that **the image's top left corner is over the media cell of your choice**. It is possible to have multiple images within one cell and have more than two pictures for a production log step.

***
#### Known Limitations
* Currently there is no way to manually create a Work Instruction without first importing one via an Excel spreadsheet (.XLSX).
* Part entry for a work instruction can be defined in the traceable parts list on a Excel spreadsheet. However, their position in the work instruction will default at Action position 0 (the top of the work instruction).

***
