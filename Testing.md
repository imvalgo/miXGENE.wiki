* S: proposed solution
* B: bug
* W: strange behaviour 
* I: suggested ideas
* N: note

### Upload dataset

* ~~Buttons "Clean" don't have associated any action.~~
   * ~~S:Is it OK to remove these buttons?~~
* It should be more intuitive what to put in the "Platform ID" an "Working unit" text boxes. Furthermore, when "Platform ID" is give, there is no reason to assign "Working unit".
* Notes for nested page "assign_phenotype_classes":
   * N: The option enabling change class or remove a sample should be more intuitive.

### Linear SVM Classifier 
* W: Classification with improperly assigned sample class stops with an error  "y contains new labels: [ nan nan nan nan nan nan ..." 
* B: Strange behaviour of wrongly configured block block.
   1. Set incorrectly an option in  "Linear SVM Classifier" (e.g., "Tolerance for stopping criteria "=-0.0001).
   2. Execute the workflow using "Run Experiment" in the top of the page (global).
   3. There is no information about error in block's execution !
   4. Click on block's "Run block", this action causes an error without possibility to reset this error state. (When page is refreshed, the problem disappears.)


### Results visualization/printing
* W: It's not possible to print results from learned classifier when we don't use any ResultsContainer.
* W: Input variable is named "results_container". I: "Input data"

### k-fold CV
* I: Rename "New input field" to, e.g., "Define new input variable".
* B: Unable to remove an output variable.



