# UI package

## Overview
This package includes classes and styling for the user interface, including controls and buttons, tables, menus and tabs.

**Contents**

- Form.js
- LinkCtrl.js and child LinkCtrl classes
- RespTable.js
- TabControl.js
- TabPanel.js

**Brief description**

_Form.js_

The _Form_ class is used to create forms on the page. It is used with its static methods open() and close(). The _Form_Import_ and _Form_Color_ classes both calls the _Form_ class internally.
The class keeps track of the number of forms opened and closed and ajust the appearance and position of the mask used to block access to any control below the form accordingly.

_LinkCtrl.js_

All HTML inputs have a related _LinkCtrl_ class that allow manipulation of the input on the page using the same set of methods, notably setValue() and getValue().
A LinkCtrl essentially wraps the input with a legend or a span using a common styling defined in the LinkCtrl.css file, making all of them consistent, in particular the hovering and clicking effects.
An instance of LinkCtrl class can be created by invoking the static method new() of the LinkCtrl class:

`LinkCtrl.new(type, options)`

Where _type_ is the type of input desired provided as a string, and _options_ an object containing the required _ID_ and _Default_ properties, plus other optional parameters controlling the behaviour and appearance of the control. The list of controls currently supported is:
"Checkbox", "Text", "TextArea", "Number", "Select", "Color", "Radio" and "File" (mind the capitalization).

Event methods are also attached to the input, notably the onChange() method that triggers when the value of the control changes.

_RespTable.js_

This class provides method to create and edit tables using a styling consistent with that of the LinkCtrl objects.

_TabControl.js_ _and_ _TabPanel.js_

These two classes are used to create and edit menus and tabs. The _Layout_ property of the object defines the appearance of the tab/menu. Currently "Horizontal", "Menu" and "Vertical" are supported.