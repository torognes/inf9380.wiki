The Sigma2 project account for the course is nn9988k.

If you have a Sigma2 user account already you may use that one.

If not, please follow this procedure:

* Reset your password as described here: https://www.sigma2.no/how-reset-passwords

    * Go to https://www.metacenter.no/user/reset/
    * Enter your username (UiO username if you got that or the one sent you by email)
    * An activation key will be sent by SMS to your mobile (number indicated in email)
    * Click "Send activation key"
    * Then on the next page, enter the activation key received by SMS
    * Specify the resource "Saga"
    * Click "Create temporary password"
    * Then on the next page, select resource Saga
    * Enter the temporary password received by SMS.
    * Enter your new password twice.
    * Click change password

* Then wait for 15 minutes

* Then log in on the Sigma2 website
    * Go to https://www.metacenter.no/user/login/
    * Enter username, your new password and specify the resource as "Saga"
    * You may have to change your password again. If so, you'll have to wait for 15 more minutes (not an hour as indicated).

* Finally you may log in to Saga

    * Using ssh in a terminal: `ssh username@saga.sigma2.no` (replace `username` with your real username)
    * You can also use Putty or another terminal application if you are using Windows

* To check that you have access to the nn9988k project:

    * Type the command `projects` and see if it lists project nn9988k
    * See if you have access to the project folder by running this command: `ls /cluster/projects/nn9988k`
