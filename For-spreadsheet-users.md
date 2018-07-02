# Mesh for spreadsheet users

Mesh is a spreadsheet program that's supercharged with the best tools used by professional programmers. 

Just like spreadsheets, in Mesh you select cells with your arrow keys or mouse and type values or formulas into them.

The difference is that you write Mesh's formulas in a programming language called JavaScript, the [most popular technology in the world](https://insights.stackoverflow.com/survey/2018/#technology). Behind the scenes, Mesh turns your actions in the spreadsheet into code.

In fact, Mesh spreadsheets *are* code, stored as text files, and that means they're much more capable than normal spreadsheets:

- powerful data generation and processing
- easily compare differences between spreadsheets
- use spreadsheets as inputs to other programs (such as a calculation engine for a website).

## How do I use Mesh compared to Excel?

There are three big differences.

### #1: Cell references are just names

The first is that in Mesh formulas, you can't refer to cells based on their location (eg `=A1`). Instead, every piece of data has a name.

Mesh therefore shows cell names on the spreadsheet. So in Excel, if you select an empty grid square, type something and press Enter, that would put what you entered into the cell as an anonymous value. But in Mesh, it will create a 'value' cell with a name label to its left.

### #2: Formulas are more powerful, but have less built-in functions

JavaScript is a powerful programming language, so Mesh formulas can do a lot more than Excel formulas:

- tables that can grow or shrink themselves based on a length value in the spreadsheet
- array formulas that know how to lay themselves out on the grid, expanding or shrinking the number of cells as necessary (no Ctrl-Shift-Enter required!)
- get a list of unique values: `=new Set(array)`
- filter out values from a list based on a condition: `=array.filter(function(item) {return item > 30})`
- creating temporary variables in formulas, instead of repeating yourself.

However, because JavaScript was originally designed for the needs of webpage creators, it doesn't include the same kinds of functions that Excel does (although you can [import](https://github.com/sutoiku/formula.js) [equivalents](https://github.com/handsontable/formula.js)).

For example, while summing a column in Excel is as simple as `=SUM(tableColumn)`, JavaScript doesn't include a built-in `SUM` function - you can either import a library or write one yourself (the equivalent is `=array.reduce(function(total, value) {return total + value}, 0)`). We're thinking about ways to make this easier.

### #3: Dates are more complicated

In Excel, dates are just numbers, so it's easy to do arithmetic with them.

In JavaScript, dates take into account timezones, so they're more than just a number. They're more precise, but harder to work with for basic tasks. We're working on making them easier to use.