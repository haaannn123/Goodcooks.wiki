## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a the landing page.
      * So that I can easily log out to keep my information secure.

## Books
### Create Books
* As a logged in user, I want to be able to create a book to store all my book info.
    * Book form will require :
        * book image
        * Author
        * title
        * description
        * published date
        * price
    * I would like the website to inform me of any validations I failed to pass. 
    * After creating the book, I would like to be redirected to the book detail page to see the book I've just created.

### Viewing Book
* As a logged-in user, I should be able to see a preview of the book on the landing page. Once clicked, I should be redirected to that individual book's page.
    * Individual book page, if logged in, should show:
        * Book details including title, author, description, price, image(s), and published date. 
        * Reviews(newest first)
        * Bookshelves status drop-down
    * If I am the owner of the book, show an extra button to edit book if desired.

### Updating Book
* As the book owner, all book updates must be done on the update book page.
    * Update book page will show all books and have an update button on each book.
        * When update is clicked, user will be redirected to edit book form with all fields pre-filled in with current book info.
    * On save of new info, user will be redirected to individual book page with updated information.
        
### Delete Book
* As the book owner, all book delete requests must be done on the book page.
    * Owner book page will show all books and have a delete button on each book.
        * When delete button is clicked, a confirm window will pop up asking user if they are sure they want to delete.
        * If no is clicked, closes window and nothing is deleted.
    * Once deleted, owner will be redirected to owner book page and deleted book will not be shown anymore.


## BookShelf
### Create Bookshelf
* As a logged in user, I want to be able to create a bookshelf category to store all my book status.
    * Bookshelf will include:
        * pre-made status: 
           * read
           * to_read
           * currently_reading
        * book
        * inner button to create a new "shelf" category.
    * I would like the website to inform me of any validations I failed to pass. 
    * After creating the bookshelf category, I would like to be redirected to the profile page to see the bookshelf category I've just created.

### Viewing BookShelf
* As a logged-in user, I should be able to see my bookshelf on my profile page. Once the category is clicked, I should be able to view the books under that category.
    * Profile page bookshelf, when logged in, should show:
        * Book details including title, author, description, price, image(s), and published date under each category/status. 
        * Reviews and stars
        * Bookshelves panel
    * If I am the owner of the book, show an extra button to edit book if desired.

### Updating BookShelf category/status
* As the bookshelf owner, all bookshelf updates must be done on the profile page.
    * Profile page will show all books and have an update button on each book.
        * When update is clicked, user will be redirected to profile page with all fields pre-filled in with current book info.
    * On save of new info, user will be redirected to individual book page with updated information.
        
### Delete BookShelf category/status
* As the book owner, all book delete requests must be done on the profile page.
    * Owner profile page will show all categories/statuses and have a delete button on each category/status.
        * When delete button is clicked, a confirm window will pop up asking user if they are sure they want to delete.
        * If no is clicked, closes window and nothing is deleted.
    * Once deleted, owner will be redirected to profile page and deleted category/status will not be shown anymore.