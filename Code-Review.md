### The following guidelines should be followed for all code reviews.

* Each code review should be assigned to two separate users.
* At a minimum, there should be one senior developer assigned to the code review.
* The second resource can be a junior team member.
* Each reviewer should pull the branch and locally run the code to test it.
* When the code is approved, the comment should show a +1.
* If the code needs edits, the reviewer should tag the owner of the story along with their comments.

### The following is a list of minimum requirements for code to pass a review.

**HTML**
* Close tags.
* Never use inline styles.
* Keep the syntax organized. 
* Indent nested elements
* Use double quotes, not single or completely omitted quotes
* Use of practical ID and classes names and values.

**CSS**
* Styles should not be nested more than four times (example: .class > ul > li > a)
* if a style is attached to an ID, it should not be nested.
* Organize your code with comments. 
* Write code using multiple lines and spaces. 
* Use proper class names.
* Modularize styles for reuse. 
* Make it readable.

**JavaScript**
* JavaScript should be error free according to JSHint
