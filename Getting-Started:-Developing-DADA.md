In order to develop for **Daily Arena Deck Advisor**, you will need access to Visual Studio 2017, as well as some other software and plugins. The good news is that everything you need is available free of charge (as long as you are an indie developer)!

## Download VS 2017 Community Edition 
You can get _VS 2017 Community Edition_ by first creating a _Visual Studio Dev Essentials_ account at https://visualstudio.microsoft.com/dev-essentials/, opening the **Downloads** tab, selecting **Visual Studio 2017**, and then selecting **Visual Studio Community 2017 (version 15.9)**.

![Download VS 2017 Community Edition](https://www.dailyarena.net/wp-content/uploads/2019/08/01_download_vs_2017_community.png)

## Install VS 2017 Community Edition
Then let the installer do its thing...

![Install VS 2017 Community Edition](https://www.dailyarena.net/wp-content/uploads/2019/08/02_install_vs_2017_community.png)

## Select Components
The next step of installing _VS 2017_ is to select the components you want to install. You can choose anything you think you might like to mess with in the future here, but for **Daily Arena Deck Advisor** development, the main thing is to select **.NET Desktop Development**, and all of the **.NET Framework Development Tools** options.

![Select Components](https://www.dailyarena.net/wp-content/uploads/2019/08/03_select_components.png)

## Clone the Github Repo
Now that you have _Visual Studio 2017_ installed, it's time to create a local clone of the **Daily Arena Deck Advisor** repository on Github. To do that, select the _Team Explorer_ tab on the right-most pane in _Visual Studio_, select _Clone_ under _Local Git Repositiories_, enter the address of the **DADA** Github repository (https://github.com/jceddy/DailyArenaDeckAdvisor), select a location on your machine where you want to keep the local copy of the repository, and click **Clone**.
  
![Clone the Github Repo](https://www.dailyarena.net/wp-content/uploads/2019/08/04_clone_github_repo.png)

## Install Wix Extension for VS 2017
**Daily Arena Deck Advisor** uses a tool called _Wix_ to create and manage the installer program. In order to use this, you first need to install the **Wix Extension for VS 2017**, which you can download from https://marketplace.visualstudio.com/items?itemName=WixToolset.WixToolsetVisualStudio2017Extension.

![Install Wix Extension for VS 2017](https://www.dailyarena.net/wp-content/uploads/2019/08/05_intall_wix_extension.png)

## Install Wix Toolset
You will also need to install the **Wix Toolset**, which you can download here: https://wixtoolset.org/releases/

![Install Wix Toolset](https://www.dailyarena.net/wp-content/uploads/2019/08/06_install_wix_toolset.png)

## Test Build
Now that you've installed all of the required tools, open the **Daily Arena Deck Advisor** solution in _VS 2017_ and do a test build by selecting _Build_->_Build Solution_.

![Test Build](https://www.dailyarena.net/wp-content/uploads/2019/08/07_test_build.png)

## Build Output
Information about the status of the build will be output to the _Output_ pane. The **Daily Arena Deck Advisor** contains four projects (the installer, the launcher, the updater, and the actual application), so you should see four projects successfully built in the output.

![Build Output](https://www.dailyarena.net/wp-content/uploads/2019/08/08_build_output.png)

## Sync with Github
At any time, you should be able to sync your local repository with the main repository on Github by selecting _Sync_ under _Synchronization_ in the _Team Explorer_ pane.

![Sync with Github](https://www.dailyarena.net/wp-content/uploads/2019/08/09_sync_with_github.png)

## Commit Change
After changing one or more files in the **Daily Arena Deck Advisor** solution, you can commit the change to your local repository by right-clicking on any of the modified files in the _Solution Explorer_, and selecting _Commit_.

![Commit Change](https://www.dailyarena.net/wp-content/uploads/2019/08/10_commit_change.png)

## Add Comment and Commit All
Selecting _Commit_ in the _Solution Explorer_, will bring you to a _Changes_ pane, where you can commit them by selecting _Commit All_ after providing a comment describing the changes being committed.

![Add Comment and Commit All](https://www.dailyarena.net/wp-content/uploads/2019/08/11_add_comment_commit_all.png)

## Sync Changes
Once your changes are committed locally, click the _Sync_ link to push them up to the main repository on Github.

![Sync Changes](https://www.dailyarena.net/wp-content/uploads/2019/08/12_sync_changes.png)

## Push Commit
The _Synchronization_ panel shows all local changes that you have not yet pushed to the repository on Github, as well as any changes that have been merged into the Github repository since the last time you synchronized with it. You can pull new changes to your local repository by clicking the _Pull_ link under _Incoming Commits_, and you can push your changes to the remote Github repository by clicking the _Push_ link under _Outgoing Commits_.

![Push Commit](https://www.dailyarena.net/wp-content/uploads/2019/08/13_push_commit.png)

## Commit Pushed
After pushing changes you can verify they were pushed correctly by opening/refreshing the main repository page on Github.

![Commit Pushed](https://www.dailyarena.net/wp-content/uploads/2019/08/14_commit_pushed.png)
