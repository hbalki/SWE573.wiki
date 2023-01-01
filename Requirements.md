## A. Functional Requirements
### A.1 Registration
      1. Users shall be able to register using e-mail address.
      2. Users should confirm their e-mail addresses.
      3. Users shall provide a secure password which is longer than 8 characters and includes one uppercase or one special character.
      4. Users shall have unique username.

### A.2 User
      1. Users shall be able to login in with their e-mails and passwords.
      2. Users shall be able to reset their passwords if they forget password or enter wrong passwords for three times.
      3. Users shall be able to have and edit their own profile pages.
      4. Users shall be able to write brief introduction about themselves.
      5. Users shall be able to search any post with keywords.
      6. Users shall view the recent activity of other users in profile pages.
      7. Users shall be able to like or dislike other users.
      8. Users shall be able to comment to posts.
      9. Users shall be notified about the posts which are shared with them.
     10. Users shall be able to create posts.
     11. Users shall be able to share invitation link to others.
     12. Users shall be able to add profile picture.
     13. Public and private files can be created by users. Public files are accessible to and shareable with anybody.
     14. Content is able to be grouped by user, under the titles such as business, entertainment, sport, music, science, art, school and etc.
     15. Users and their followers shall have the ability to rate content.
     16. Top rated contents shall be highlighted.
     17. Users shall have the ability to assign tasks to their and others contents.
     18. The application shall remind the contents at a predetermined frequency by the users.
     19. If user does not complete task in time, then the web app shall send notification to user.

## B. Non-Functional Requirements

### B.1 Infrastructure
      1. Django shall be used as framework.
      2. By following MVT design pattern, the data of users and learning spaces shall be stored and retrieved by model.
      3. By following MVT design pattern, the display of the learning space platform shall be rendered by template.
      4. By following MVT design pattern, business logics for feedback mechanism shall be placed in view.
      5. By following MVT design pattern, view shall respond HTTP requests.
      6. The platform language shall be English.
      7. The platform shall support Mozilla and Chrome browsers.

### B.2 Data Storage
      1. Relational database shall be used to store users’ data.
      2. Relational database shall be used to store the data of collaborative spaces.

### B.3 Security & Privacy
      1. The platform shall not allow the users to manipulate the data of other users.
      2. Users shall agree to Terms of Service and Privacy Policy which complies with KVKK and GDPR.

      




