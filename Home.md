# Welcome to the _PlateEditor_ wiki!

This wiki has been designed to give more information about the classes and API used in the source code of _PlateEditor_.
It is a work-in-progress, thank you in advance for your patience!

## General overview

The source code is divided into four independent packages:
- editor.min.js regroups the classes needed by the plate layout editor;
- analyzer.min.js regroups the classes needed for data aggregation (including the Z-score calculation);
- shared.min.js regroups the classes needed for the user interface, as well as file parsing, mapping and plate pairing;
- ui.min.js regroups the classes needed for the user interface.
All classes and functions were written as independent JS files, organized in four folders named after the package to which they belonged (editor, analyzer, shared, ui). The packages were built by merging together all files from a single folder and minifying the resulting file, using [Gulp](https://gulpjs.com/). The cascade style sheet (CSS) files used by the web application were written and packaged the same way, merged and minified using [Gulp](https://gulpjs.com/). Each JS package file has an associated CSS package file (editor-styles.css; analyzer-styles.css, and shared-styles.css and ui-styles.css). To simplify the development and bug-tracking process, source maps were also generated with [Gulp](https://gulpjs.com/).