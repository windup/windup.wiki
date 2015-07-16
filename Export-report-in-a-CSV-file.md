:ProductName: Windup
:ProductShortName: Windup

[[Export report in a CSV file]]
=== Export report in a CSV file

Exporting the report to a CSV file is useful for being able to show the needed effort in spreadsheet tools. Currently, exporting functionality supports exporting all Classifications and Hints generated in the project.

==== Enable exporting functionality
To enable exporting of the report into CSV file, run windup with --exportCSV flag. A CSV file will be then created in the output directory.

==== CSV data structure

CSV data contains this data:
 * Rule Id - ID of the rule that generated the given item
 * (Problem type - Classification vs. Hint) - "Hint" or "Classification"
 * Title - A title of the classification/hint. This line sums up the issue.
 * Description - Description of the issue for which was this item registered.
 * Links - Links to some additional resources reasoning about the issue. A link consists of two attributes, a link and a description of the link
 * Application - A name of the application for which this item was generated.
 * File Name - A name of the file in which was this item generated.
 * File Path - A file path of the file in which was this item generated.
 * Line - A number of line for which was this item generated in the given file.
 * Story points - Number of story points reflecting the difficulty of the current item. A story point is a arbitrary measure used by Scrum teams.


