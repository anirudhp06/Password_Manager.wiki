Welcome to the wiki of Password_Manager!!

# How to Use?

**This Python script is made for those who want to store their passwords securely on their PC/device.**
### To download the latest version visit here: https://github.com/anirudhp06/Password_Manager/releases

# Requirements:
1. Python 3.6+
> Download from here : https://www.python.org/downloads/
2. Stable Internet Connection (for first time installation)
That's it!!!

# Walkthrough:
1. To launch/open the script double-click on  `password_manager_v1.0.pyc`
2. This will start the script and if this is the first time you are opening the script, it will start auto-config.
3. The program will install modules from internet for it to work, so make sure to have internet connection.
4. Once the program has finished downloading module it will ask u to restart the program, please restart the `password_manager_v1.0.pyc` file.
5. Once you have restarted script it will ask you to create new MASTER PASSWORD
> REMEMBER: If you lose/forget your master password you cannot retrieve back your passwords as they will be encrypted.
6. After you have set up MASTER PASSWORD the program will now allow you to store the passwords.
7. You can observe a `.txt` file being created in location where `password_manager_v1.0.pyc` is located. the `.txt`.
8. The `.txt` file will contain your <account_name>|<password>, <password> will obviously be encrypted so all you can see is long string of characters
> REMEMBER: Dont not edit or mess with `.txt` file, editing the `.txt` file will directly affect your passwords and they might be recoverable.

***
Once the first time setup is done from the next time you will be prompted to enter MASTER PASSWORD to proceed, if you have entered incorrect password the program will close.

* The MASTER PASSWORD & key to encrypt and decrypt password will be stored in other directory (I will not mention in the Wiki, you are free to look the code for location)
* Also the MASTER PASSWORD is encrypted so you really will not know what is your password unless you have note it down.
