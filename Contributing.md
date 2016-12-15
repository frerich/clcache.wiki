Being an open source project, clcache greatly benefits from many people contributing to the project. Contributions can come in many forms, e.g.

* Code patches
* Code reviews
* Ideas

However, please note that there are many users of clcache with different needs -- some use the Visual Studio IDE, others don't. Some have a CMake-based build system, others use plain batch files. Some build with many concurrent invocations, others don't. Hence, every change to the program should be carefully evaluated.

### Commit Logs

To help with such evaluations and debugging, it's vital to have good commit logs which not only explain _What_ was changed (this is usually evident from the code change itself, unless the change is too large -- in which case it probably should not have been a single commit in the first place) but also _Why_. The following pages are very much recommended for some good guidelines on how to write useful commit logs:

* [5 Useful Tips For A Better Commit Message](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message)
* [A Note About Git Commit Messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
* [How To Write A Git Commit Message](http://chris.beams.io/posts/git-commit/)

### Performance Improvements

In case you'd like to submit a patch which improves performance, please make sure you provide reliably (and verifyable) performance metrics which demonstrate the extend and impact of the change. clcache is all about performance, and it's time consuming and difficult to have a good discussion about performance without having cold hard numbers at hand.