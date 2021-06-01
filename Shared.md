# Shared package

## Overview
This package includes the classes necessary for file import, streaming and mapping, as well as other classes and functions needed in both the [[Editor|Editor]] and [[Analyzer|Analyzer]] packages.

**Contents**
- CSSCOLORS.js
- Decimal.js
- InputObject.js and child InputObject classes
- InputParser.js and child InputParser classes
- Mapper.js and child Mapper classes
- Pair.js
- Pairing.js
- Reporter.js

## Input Parsing

**Introduction**

In _PlateEditor_, files are streamed client side to ensure fast and secure data processing.
Parsing for txt/csv files are powered by the PapaParse library (https://www.papaparse.com/), while excel file parsing is done internally by the InputParser_XLS and InputParser.XLSX classes. A wrapper class InputParser_Papa is used to provide a consistent interface while parsing txt/csv files, which is basically the stream() method.
The stream method runs a provided step function on each row of data parsed from the file, using the parser configuration. It can also be provided an optional complete method that runs once the last row of data has been sent. Other options can be specified but this is mostly for internal use.

`parser.stream(step, complete, options)`

**Step function**

The step function will be executed on each valid row with the following arguments (in this order):
- row: the row received from the parser, as an array of values
- index: index of the row being transferred, incremented each time a valid row is sent by the parser. This index is 0-based.
- parser: a parser object that can be used to prematurely terminate the parsing, by calling its abort() method. The parser object also exposes a FirstParsed property, as a boolean indicating whether the file has already been pre-processed or not.
- parsingConfig: an object holding the parsing options from the parser and can be used to store/read additional properties on the fly as the parsing progresses

**Complete function**

The complete function will be executed once the last row of data has been parsed and receive the following arguments (in this order):
- rowNumber: the total number of valid rows that were parsed and sent to the step function
- parsingConfig: an object holding the parsing options from the parser and can be used to read additional properties stored during the parsing by the step function
