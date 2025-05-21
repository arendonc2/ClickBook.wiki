# 1.    Project requirements

| Requirement Identifier | Requirement Description | Developed (Yes / No)     | Sprint |
|-------------------------|---------------------------|--------------|--------|
| RF1  | While a user is in the preferences form the system shall allow them to select one or more genres of their interest. | Yes | 1 |
| RF2  | While a user is in the preferences form the system shall allow them to type in the authors they would like to read. | Yes | 2 |
| RF3  | While a user is in the preferences form the system shall allow them to indicate whether they prefer short or long reading. | Yes | 2 |
| RF4  | While a user is in the preferences form the system shall allow them to enter which books they have previously enjoyed within the selected genres. | Yes | 2 |
| RF5  | While a user is in the preferences form the system shall allow them to indicate whether they prefer classic or contemporary narrative. | Yes | 2 |
| RF6  | ClickBook SHALL generate a list of recommendations based on the responses to the preferences form. | Yes | 3 |
| RF7  | The system shall display basic info about the recommendations. | Yes | 3 |
| RF8  | The system could display the disponibility of books in online or physical stores. | Yes | 4 |
| RF9  | If the user wants new recommendations, then the system shall offer the possibility to answer the form again. | Yes | 1 |
| RF10 | ClickBook should provide the user with the ability to search for books through a search bar and display relevant information about them. | Yes | 2 |
| RF11 | ClickBook should provide the user with the ability to rate the recommendations received by the IA. | Yes | 3 |
| RF12 | ClickBook SHOULD provide the user with the ability to write comments and reviews about the books. | Yes | 3 |
| RF13 | ClickBook could provide the user with the ability to save recommended books to a favorites list. | Yes | 3 |
| RF14 | ClickBook could provide the user with the ability to mark recommended books as “to be read” , "reading" , “read”. | Yes | 4 |
| RF15 | The system should have a history about the recommendations. | Yes | 4 |
| RF16 | ClickBook should provide the user with the ability to enable the activation of notifications about suggested books of interest. | No | No  |
| RF17 | ClickBook could provide the user the ability to share the list of recommendations via link. | Yes | 4 |
| RF18 | If the user is logged in, then ClickBook SHALL provide the ability to select the language in which they wish to navigate the platform. | Yes |  4 |
| RF19 | ClickBook should register the user using data such as e-mail address, username and password. | Yes | 2 |
| RF20 | If the user has registered, then ClickBooks should provide the user with the ability to log in with email and password. | Yes | 2 |
| RF21 | If the user forgets his password, then the system should allow to recover the password via e-mail. | No | No  |


# 2.    System design 

## 2.1.   Deployment View
[Deployment View](https://eafit-my.sharepoint.com/:i:/g/personal/arendonc2_eafit_edu_co/EUEAzJhquBtEuK_bfvOCvKkBHO5VYkpHVCHx_HdONTx-vA?e=IPxnVZ)

## 2.2    Component View
[Component View](https://eafit-my.sharepoint.com/:b:/g/personal/arendonc2_eafit_edu_co/EVnEo-M4nBhDrwiEU4YNL34B8hZ3fGsKMgv24Zxss2qfAA?e=hC9rTa)

## 2.3    Data Model
[Data Model](https://eafit.sharepoint.com/:b:/s/ClickBook-P1/Ee100J0hs-FMo5ocYNaktLABMDKHgWQBV4clueUFFGq2dQ?e=wjZwII)

# 3.    Usability analysis 

| Comment / Observation                                                  | Possible Improvement Action                                         | Improvement Implementation (Yes / No) |
|------------------------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------|
| The navbar has many things, it will be better if it was cleaner       | To do a dropdown menu                                               | No                                     |
| There are parts where there are language mixes                        | Correct those parts                                                 | Yes                                    |
| The select language can be used without be register                   | To move the select language form out of the profile                 | Yes                                    |
| The navbar is messy                                                   | To put more spaces in the navbar                                    | Yes                                    |
| When page is in a specific language, book’s descriptions are in that language | To store in the database both descriptions, English and Spanish | No                                     |
| In other websites login and signup buttons are in the right of the navbar | Put those buttons in the right of the navbar                     | Yes                                    |
| There are endless books on the home of the website                    | Divide the home into different categories                           | No                                     |


# 4.    Repository 

Repository link: https://github.com/arendonc2/ClickBook.git

![Evidence of page deployment](https://github.com/iacostap23/taller1/blob/main/Imagen%20de%20WhatsApp%202025-05-20%20a%20las%2022.20.42_1864b7d8.jpg)
![Evidence of page deployment](https://github.com/iacostap23/taller1/blob/main/Imagen%20de%20WhatsApp%202025-05-20%20a%20las%2022.21.36_3451cf93.jpg)


# 5.    Video 

Link: https://youtu.be/qwiiaLlPlik?si=FGB20xDzFfXty6C0

# 6.    Project Management

## 6 .1. Backlog
Backlog link : https://github.com/users/arendonc2/projects/3


**ID: RF1**  
**Requirement:** While a user is in the preferences form, the system shall allow them to select one or more genres of their interest.  
**Validation:** There is a button that when the user clicks on it, it appears all the genres saved to select.  
**Tasks:**  
1.Implement genre selection button.  
2.Connect genres list with backend to fetch saved genres.  
3.Test the genre selection functionality.  
**Completed:** Yes  
**Responsible:** Alejandro Rendón  

**ID: RF2**  
**Requirement:** While a user is in the preferences form, the system shall allow them to type in the authors they would like to read.  
**Validation:** There is a search box where the user can write the name of the author.  
**Tasks:**  
1.Create search box for authors.  
2.Integrate backend API to fetch author suggestions.  
3.Test the search functionality for authors.  
**Completed:** Yes  
**Responsible:** Alejandro Rendón  

**ID: RF3**  
**Requirement:** While a user is in the preferences form, the system shall allow them to indicate whether they prefer short or long reading.  
**Validation:** A button that opens a select menu with different options of the extension of the book.  
**Tasks:**  
1.Design a dropdown for reading preference (short/medium/long).  
2.Link the dropdown options to user preferences.  
3.Conduct user testing to ensure the preference is saved correctly.  
**Completed:** Yes  
**Responsible:** Juan Sebastián  

**ID: RF4**  
**Requirement:** While a user is in the preferences form, the system shall allow them to enter which books they have previously enjoyed within the selected genres.  
**Validation:** A search box shall be provided where users can write book titles they have enjoyed, separated by commas.  
**Tasks:**  
1.Create input field for enjoyed books.  
2.Storing enjoyed books in the database.  
3.Integrate the selection into the user's preference form.  
**Completed:** Yes  
**Responsible:** Juan Sebastián  

**ID: RF5**  
**Requirement:** While a user is in the preferences form, the system shall allow them to indicate whether they prefer classic or contemporary narrative.  
**Validation:** There will be a dropdown list with two options: classic or contemporary.  
**Tasks:**  
1.Design a drop-down menu with “Classic” and “Contemporary” options.  
2.Configure the database to store the user's selection.  
3.Integrate the selection into the user's preference form.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF6**  
**Requirement:** ClickBook SHALL generate a list of recommendations based on the responses to the preferences form.  
**Validation:** 12 recommended books will be displayed, each in a Bootstrap card with their respective information.  
**Tasks:**  
1.Create a backend function to process the responses from the preferences form and generate a list of 12 recommended books.  
2.Design the cards in Bootstrap to display the information of each recommended book (title, author, genre, etc.).  
3.Integrate the functionality so that the recommendations are automatically displayed when the user completes the preferences form.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF7**  
**Requirement:** The system shall display basic info about the recommendations.  
**Validation:** Each book recommended by the AI will display its image, title, synopsis, genre, etc.  
**Tasks:**  
1.Implement the display of basic book information (image, title, synopsis, genre).  
2.Connect the backend to display the recommended books data.  
3.Ensure that the data is presented correctly on the recommendation cards.  
**Completed:** Yes  
**Responsible:** Alejandro Rendón  

**ID: RF8**  
**Requirement:** The system could display the disponibility of books in online or physical stores.                                                                        
**Validation:** The 'Book Availability' tab presents a search bar where the user can enter the title of the book to check its availability.                   
**Tasks:**  
1.Design the interface “‘Book availability’” including the search bar.                 
2.Connect to external API to query book availability.      
3.Show results with store or library information and book format.      
**Completed:** Yes  
**Responsible:** Juan Sebastián  

**ID: RF9**  
**Requirement:** If the user wants new recommendations, then the system shall offer the possibility to answer the form again.  
**Validation:** When the user receives recommendations, there is a button that shows the possibility to fill the form again.  
**Tasks:**  
1.Implement a "fill form again" button on the recommendations page.  
2.Link the button to reset the user's previous answers.  
3.Test the form reset functionality after clicking the button.  
**Completed:** Yes  
**Responsible:** Juan Sebastián  

**ID: RF10**  
**Requirement:** ClickBook should provide the user with the ability to search for books through a search bar and display relevant information about them.  
**Validation:** There is a search bar. It allows searching for information about books.  
**Tasks:**  
1.Implement a book search bar on the homepage.  
2.Integrate search results with book information.  
3.Test search functionality for various book titles.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF11**  
**Requirement:** ClickBook should provide the user with the ability to rate the recommendations received by the AI.  
**Validation:** Under each book's information, five stars will appear, which the user can click on to rate the recommendation.  
**Tasks:**  
1.Implement rating stars under each recommended book.  
2.Program the functionality so that when a star is clicked, the rating is saved.  
3.Ensure that the rating is correctly displayed to the user and saved in the database.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF12**  
**Requirement:** ClickBook SHOULD provide the user with the ability to write comments and reviews about the books.  
**Validation:** At the end of the book information, there is a button that says “see reviews”, where the user can visualize what other people have written about the book and after that, visualize a box where he/she can add his/her comment.  
**Tasks:**  
1.Create a “Comment” button below the book information.  
2.Allow users to submit and display comments.  
3.Programming the functionality to save user comments in the database.  
**Completed:** Yes  
**Responsible:** Juan Sebastián  


**ID: RF13**  
**Requirement:** ClickBook could provide the user with the ability to save recommended books to a favorites list.  
**Validation:** Below the book information there is a heart emoji symbolizing the favorites. The list is displayed by clicking on the “Favorite books” tab.  
**Tasks:**  
1.Create a button to add books to the favorites list.  
2.Ensure users can add and remove books from the favorites list.  
**Completed:** Yes  
**Responsible:** Juan Sebastián  

**ID: RF14**  
**Requirement:** ClickBook could provide the user with the ability to mark recommended books as “to be read” , "reading" , “read”.  
**Validation:** In the book information there is a drop-down with the options mentioned above. These books are on the home page.                                  
**Tasks:**  
1.Implement a dropdown to mark books as "to be read" or "read."  
2.Display the book status on the homepage.  
3.Test the functionality of marking books and updating the status.  
**Completed:** Yes  
**Responsible:** Isabela Acosta 

**ID: RF15**  
**Requirement:** The system should have a history of recommendations.  
**Validation:** A tab called 'Recommendation History' has been added to the user's profile, showing the list of recommended books that have been rated by the user himself.                                                                                                                                                                   
**Tasks:**  
1.Create the tab 'History of recommendations' within the user's profile.
2.Show in this tab the title of the book and the rating given by the user.   
**Completed:** Sí                                                                                                                                                            
**Responsible:** Alejandro Rendón  

**ID: RF16**  
**Requirement:** ClickBook should provide the user with the ability to enable the activation of notifications about suggested books of interest.  
**Validation:** There should be an option in settings with a toggle button to enable or disable notifications. When enabled, a confirmation message should be displayed.  
**Tasks:**  
1.Add toggle button in settings for enabling/disabling notifications.  
2.Implement notification service to alert users about book recommendations.  
3.Test notification functionality for different user settings.  
**Completed:** No  
**Responsible:** Alejandro Rendón  

**ID: RF17**  
**Requirement:** ClickBook could provide the user with the ability to share the list of recommendations via link.  
**Validation:** There should be a “Share” button on the recommendation page. When clicked, a unique link with a copy button should be generated.  
**Tasks:**  
1.Implement a "Share" button on the recommendations page.  
2.Generate a unique URL for each list of recommendations.  
3.Test the sharing functionality and ensure the link is copied correctly.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF18**  
**Requirement:** If the user is logged in, then ClickBook SHALL provide the ability to select the language in which they wish to navigate the platform.  
**Validation:** There should be a drop-down menu under configuration with language options. When you select one, the interface should automatically update and save the preference.  
**Tasks:**  
1.Implement a language selector in the user profile settings.  
2.Save user language preference in the database.  
3.Ensure the interface updates to the selected language.  
**Completed:** Yes  
**Responsible:** Alejandro Rendón 

**ID: RF19**  
**Requirement:** ClickBook should register the user using data such as username, and password.  
**Validation:** There should be a registration form with  username, and password fields and a “Register” button.  
**Tasks:**  
1.Create the user registration form with required fields.  
2.Implement backend registration functionality.  
3.Automatically redirect to the home page.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF20**  
**Requirement:** If the user has registered, then ClickBooks should provide the user with the ability to log in with username and password.  
**Validation:** There should be a login form with username and password fields, and a “Login” button.  
**Tasks:**  
1.Design the login page with email and password fields.  
2.Integrate backend login functionality.  
3.Test login flow and redirection to the homepage.  
**Completed:** Yes  
**Responsible:** Isabela Acosta  

**ID: RF21**  
**Requirement:** If the user forgets his password, then the system should allow them to recover the password via e-mail.  
**Validation:** There should be a “Forgot your password?” link on the login page. When clicked, a field should open to enter the email and send a recovery link.  
**Tasks:**  
1.Add a "Forgot your password?" link to the login page.  
2.Implement password recovery process through email.  
3.Test the password recovery functionality.  
**Completed:** No  
**Responsible:** Juan Sebastián  

## 6 .2. Weekly meetings
Link : https://github.com/arendonc2/ClickBook/wiki/Sprint-4


