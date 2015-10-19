If you wish to contribute you are free to do so, but _**please contact me first**_. I really hate to reject pull requests, but according to the goals, I can only accept code that is clear, efficient and readable so I am willing to maintain it. My requirements are not even close to those of _syncthing_, but everytime I reject a pull request I think of [this](http://docs.syncthing.net/dev/intro.html#why-are-you-being-so-hard-on-my-pull-request).

## How to contribute

Generally this is pretty straight forward: Fork the repository, push your (tested) changes to the fork and finally [send me a pull request](https://help.github.com/articles/using-pull-requests/). There may occur tons of problems, but covering all of them would go beyond the scope of this wiki. Contact me in case of problems.

## How to create extensions

To create a new extension copy the template extension and adjust the extension to your liking. Further you have to adjust the values in `metadata.json` and `CmakeLists.txt`. Pretty easy, however there are some caveats: Your extension must have a unique id; set it in `metadata.json`. To keep the code readable the main class of the extension is called `Extension` and if the extension returns an configuration widget it shall be called `ConfigWidget`. Your code will run either way, but the intention is to unify the filenames of the plugins. This would implicitly lead to naming conflicts, therefor all classes of an extensions live in a dedicated namespace. Remember to define the namespace in the `*.ui` files, too. Thats it.

## What to contribute

If you want to add functionality, write an extension. If you want to make changes to the core start a discussion first. For this contact me. Preferably by [IRC](https://img.shields.io/badge/IRC-%23albertlauncher-blue.svg?style=flat-square) to give others a chance to join the discussion, otherwise by mail at \<myusername\>@gmail.com.

If you are willing to contribute, but have no clue what to do check the roadmap or the TODO file in the repo. There is plenty of other things you can do aside from coding: Check and extend the wiki, test the applications and report issues, check the issues and try to help debugging albert and whatever you think you could do to make albert better. 

## Albert development goals

The code you commit has to fulfill the the following requirements in that order: Maintainability, Readability and efficiency. Commenting your code is mandatory. Uncommented code will be rejected.

