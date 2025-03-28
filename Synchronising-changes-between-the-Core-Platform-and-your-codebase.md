In this tutorial, we are going to take you through the process of updating your codebase with the latest changes from the Colouring Cities Research Programme (CCRP) Core Platform. We recommend that all partners take these steps regularly to make sure that all Colouring Cities platforms are in sync and include the latest updates to the code, categories and interface.

In these examples, we will be showing how we keep [Colouring Britain](https://github.com/colouring-cities/colouring-britain) up to date, but the process should work for all Colouring Cities platforms. 

_Reminder: All CCRP platforms should be 'forked' from the Core Platform, which creates a separate version of the codebase that can be worked on separately, but it will retain a connection to Core. That connection should allow you to easily pull changes from Core into your code, as well as allowing you to push changes from your code into the Core platform as part of its ongoing development._ 

(See a separate tutorial for how to push code the other way - COMING SOON)

## Step 1 - Check for Updates

If you go to the main page for your platform repository, you can see how far ahead/behind the Core Platform your branch is. The dialogue box is near the top of the page, above/next to buttons that say 'Contribute' and 'Sync Fork'.

![image](https://github.com/user-attachments/assets/d2ff2fdf-7a60-4abc-8edc-f26f82690df6)

* The '**commits ahead**' refers to how many local changes have been made to your version that differ from the Core platform. This is to be expected, as most platforms require unique local changes.
* In this case, we are interested in the '**commits behind**' info. This shows how many changes have been made to Colouring Core since the fork was created or since the forks were last synchronised.

## Step 2 - Sync Fork

Clicking on the 'Sync Fork' button will bring up the menu below.

![image](https://github.com/user-attachments/assets/7828727f-ddfc-45e9-93e0-8c997b4a169a)

## Step 3 - Update Branch
If there are no conflicting changes, you should be able to click 'Update Branch' and the changes will be automatically merged into your code. And that's it! Done! It CAN be really that simple!

However, if there are conflicting changes, you may have to create a pull request and then resolve the conflicts before you can merge the changes. Beware of overwriting local changes, particularly to files like `cc-config.json`, where changes to Core may overwrite your localisation settings. If the conflicts are relatively minor, you should be able to resolve them via the GitHub website. If they are more complex, you may need to resolve them locally by switching to the branch that was created by the pull request.
