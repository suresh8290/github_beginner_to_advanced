# github_beginner_to_advanced
this repo is for github commads

git config --global user.name     //for checking your username
git config --global user.name  "suresh Sahu"   //for setting your username

git config --global user.email   // for checking your email
git config --global user.email sureshsahu8290@gmail.com  // for setting your email

git config --global --list    //it shows your details

git clone URL    // for clone github repo in your local system

Get-ChildItem   //list of repo files

pwd  // for location 

git add README.md    //for adding it

git commit -m "feat: First change to readme.md file"  // for commit the changes

git push    // for pushing your commit or files to github

 git log --oneline  //for checking commit history

git branch -a // for checking how many branch do you have in repo 

# you can create a branch from github ui  or from terminal
 
 // if you created a branch from github ui then you have to fetch it to local systme by using this command

 git fetch   //fetch branch

 // you can create a branch using terminal by using this command

 git branch my_first_custom_branch  // for creating branch

 git checkout my_first_custom_branch   // for switching branch

 git branch -c my_first_custom_branch  //for creating and switching together

 git push -u origin my_first_custom_branch  //you can push your branch to github

ls   //it shows list of files

New-Item my_new_file_in_branch.py -ItemType File   //for creating file in active branch

git add my_new_file_in_branch.py //for uploading to github. after it we have to commit and then git push   to push on to github.

# how to make pull request from main branch

from main branch we can pull ,, and assign reviewer or we can do it self,, then merge request.

# git reset

git reset or git reset --mixed    // both are same --mixed is default

while reseting any commit or changing your branch maintain focus.
