##  Introduction

The ability to control who is able to do or see certain things on your application (e.g. make posts) will be useful. This can be done by creating user accounts in Python Flask.

We will need to:
1. Create a registration page with the right fields (name, email etc)
1. Ensure that the correct details are completed (validated)
1. Encrypt the  password
1. Store all the details in a Person Class in the database
1. Redirect the user to a login page once they have registered
1. When a login takes place, check the account exists
1. If the account exists, check that the entered password matches the encrypted password in the database
1. If all is correct, log the user in and set the status of the "session" to logged in
1. Tag the pages that a logged in user can access, so that they can benefit from being logged in.

Fortunately Python Flask can handle this relatively easily (in combination with WTForms)

## Tutorial

No single tutorial seems to cover exactly what we need, and no more. The repl here: [WTFormsUserAccountDemo](https://replit.com/@trevorstorr/WTFormsUserAccountDemo) is my attempt at combining this youtube tutorial: [ Python Flask Authentication Tutorial - Learn Flask Login ](https://www.youtube.com/watch?v=71EU8gnZqZQ) with our previous work on "pizzas/people and things". It works quite well!