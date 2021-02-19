====== Git Exercise 1 ======

Download the git software from the website below:
[[https://git-scm.com/download/win]]
Install it!

In your start menu, search for "Git Bash"
Run the following commands to define your email address and name for later git commands.
<code>git config --global user.email "iskolai.email.cimed@vajdasuli.hu"
git config --global user.name ""
</code>
Clone (basically download) the repository to your computer
<code>git clone https://github.com/vmattschool/10a.git</code>

  - Sign in with your Browser 
  - Provide your username and password 
  - After successful login, the cloned folder is located in C:\Users\[yourUserName]\10a 

Enter the folder in Git Bash with the command //cd//:
<code>cd 10a</code>

  - Open your the folder in your File browser. 
  - The cloned folder is located in C:\Users\[yourUserName]\10a
  - Create a .txt file or a folder <color #ed1c24>**__with your name__**</color>. (Right Click - New - New Text Document (Jobbklikk, új, Új szöveges dokumentum)

Switch back to the Git Bash window, enter command 
<code> git add . </code>
With this command, you added any new files to the repository. \\
The next command is: 
<code>git commit -m 'SajátNeved mappa hozzáadása' </code>
With the git commit command, you "save" your changes to your local git repository. \\
But if you want to upload it, one more command is needed:
<code> git push </code>

If there's any error message, ask me on [[https://www.facebook.com/valko2|Facebook]]!