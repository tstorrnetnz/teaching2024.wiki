# Capturing User Input
## Introduction

Almost all projects will need to get and use input from your users. This might be captured using a free text area, drop-down list, tick box, radio button etc. The type of data may be String, Integer, Time etc. In many cases it will be necessary to ensure:
1. That the user fills in field/input
1. The input is sensible (e.g. a age is a sensible number or a name is limited to less than say 30 characters)
1. That any errors are picked up and a useful error message presented until the input is correct.

Error prevention is not only a great technique to help your users, it is also required for Merit/Excellence (along with testing it works properly etc)

## WTForms

While it is possible to hand code input and error detection/correction from scratch, a much more efficient way to do this is using a Python Flask extension called WTForms. WTForms can handle data using the following input types:

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

* [WTForms documentation](https://wtforms.readthedocs.io/en/3.1.x/)