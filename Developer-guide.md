## How to contribute

This project is not even close to what I want it to be. I'd like like to invite anyone to be part of the development. Generally this is pretty straight forward: Fork the repository, push your (tested) changes to the fork and finally [send a pull request](https://help.github.com/articles/using-pull-requests/). There may occur tons of problems, but covering all of them would go beyond the scope of this wiki. Contact me in case of problems.

If you wish to contribute you are free to do so, but _**please contact me first**_. I really hate to reject pull requests, but according to the goals, I can only accept code that is clear, efficient and readable so I am willing to maintain it. My requirements are not even close to those of _syncthing_, but every time I reject a pull request I think of [this](http://docs.syncthing.net/dev/intro.html#why-are-you-being-so-hard-on-my-pull-request):

>The contributor says:  
>"I implemented a new feature in your project for you!"  
>However, the maintainer hears:  
>"I wrote some code. I’d like you to test, support, document and maintain it for me forever."  

If you want to add functionality, write an extension. If you want to make changes to the core start a discussion first. For this contact me. Preferably by [IRC](https://img.shields.io/badge/IRC-%23albertlauncher-blue.svg?style=flat-square) to give others a chance to join the discussion, otherwise by mail at \<myusername\>@gmail.com. The code you commit has to fulfill the the following requirements: Maintainability, readability and efficiency. Commenting your code is mandatory. Uncommented code will be rejected.

If you are willing to contribute, but have no clue what to do, check the roadmap or the TODO file in the repo. There is plenty of other things you can do aside from coding: Check and extend the wiki, test the applications and report issues, check the issues and try to help debugging albert and whatever you think you could do to make albert better. 

If you just want to say thanks with a donation, you can [![Flattr this](https://button.flattr.com/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=manuelschneid3r&url=https%3A%2F%2Fgithub.com%2FManuelSchneid3r%2Falbert) or consider a donation via
[![Donate via PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=W74BQPKPGNSNC).

## How to create extensions

To create a new extension copy the template extension and adjust the extension to your liking. Check the extension interface for members that you may or must implement. Further you have to adjust the values in `metadata.json` and `CmakeLists.txt`. Pretty easy, however there are some caveats: Your extension must have a unique id; set it in `metadata.json`. To keep the code readable the main class of the extension is called `Extension` and if the extension returns a configuration widget it shall be called `ConfigWidget`. This is not strictly necessary, your code will run either way, but the intention is to unify the filenames of the plugins. This would implicitly lead to naming conflicts, therefor all classes of an extensions live in a dedicated namespace. Remember to define the namespace in the `*.ui` files, too. Thats it.