# Why use github?
This site is hosted on WPI's servers, and to change the website, you simply need to change the files under the greenteam user account's designated public_html folder.

That being said, technically this Github repository is not needed. However, there are several reasons why I've decided to make the repository anyways.

## 1) Backup
By creating a git repository it backs up your changes, if you use it properly. That way if the server hosting the website crashes/get's accidentally destroyed, then you can simply re-clone the repo.

## 2) Testing
Many of WPI's clubs websites are simply hosted on WPI's servers, and changes you make to the servers files are going to update the website at once. This is really bad in terms of software development, because if you code in bugs, or changes that are not complete, then people going to the website at that time can see those errors.

By having a Github repository, you can clone the website to your own computer and test it before pushing. In addition to this, you are forced to double check, as you have to do git pull on the server for the code to be officially up.

For more information on how to test the website on your computer, go to [Testing Locally] (https://github.com/binamkayastha/GreenTeam-Website/wiki/Testing-Locally).

## 3) No need for WinSCP
With a Github project, you simply have to do a git pull on the server in order to see the changes, and don't need to deal with WinSCP, or any SCP client.