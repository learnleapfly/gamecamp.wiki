## Dependencies
* modules and virtual environments
 * for Mac and Linux users: **Anaconda**: We recommend you use `conda` to manage virtual environments, python versions, and dependencies. If you haven't yet installed it, get it from [Continuum](https://www.continuum.io/downloads).

 * For Windows users, we recommend `pip` and `virtualenv` for managing python and virtual environments.

* **git**: You should use a use [recent version of git](https://git-scm.com/download). We are currently using at least '''git 2.6.4'''. If you are using a mac, git ships with XCode, but `gitk` does not. If you like the graphical view of your git tree (and who doesn't?), we recommend you download and install a newer version.

## Installing a Kivy Development Environment
You can set up a basic python2 (or python3) environments for installing kivy as follows:

```
 conda create -n kivy2 python=2 cython pillow sphinx nose mock
 conda create -n kivy3 python=3 cython pillow sphinx nose mock
```

Pick your environment. Unfortunately, if you want to support both IOS and Android today, you should use python 2
```
  source activate kivy2
```
or in **Windows** simply
```
activate kivy2
```

As you develop apps, you may find issues that need fixing in kivy itself. Thus, if possible, we are going to set up your system to use kivy as a **developer**. Don't panic. It's better this way. If you have trouble with the workflow below, check out our [Setup Issues doc](../Setup-Issues).

* To fork the kivy repo, follow the _Code Workflow_ directions here: https://kivy.org/docs/contribute.html#code-workflow.
* Install the kivy dependencies. This will depend on your platform. Follow the instructions in the [Development Version](https://kivy.org/docs/installation/installation.html#development-version) instructions at the kivy site.
 Note you will be cloning from **your** kivy fork, not the one at `github.org/kivy/kivy`
** '''Note''': As a general rule, you should do <code>conda install</code> instead of <code>pip install</code> throughout the kivy instructions

Special Notes:
* For Ubuntu: Some of the package names are wrong
* For MacOS: There is a bug in gstreamer 1.7 (in playing mono sound files). We would recommend you install the [latests version (1.8.1)](https://gstreamer.freedesktop.org/) instead.
* For Windows: You need to `pip install kivy` before you can install the development version of kivy (from github). Once you have followed the [Use Development Kivy](https://kivy.org/docs/installation/installation-windows.html#use-development-kivy) instructions, do the pip install then do the `python setup.py` installation.

* Set up your PYTHONPATH. From the **kivy build directory**
```
 echo -e "\nexport PYTHONPATH=`pwd`:\$PYTHONPATH" >>~/.bash_profile
```

Now source it to update your pythonpath:
```
source ~/.bash_profile
```

You should see something like this:
```
 tail ~/.bash_profile
 ...
 export PYTHONPATH=/path/to/dev/dir/kivy:$PYTHONPATH
```

* Finally, test your installation:
```
make test
```


## Kivy Development Resources
* Kivy developers are **very** helpful on IRC. If you're writing kivy code, it's a good idea to stay logged-in to the kivy IRC channel: [#kivy](https://botbot.me/freenode/kivy/) on Freenode, both to ask questions, and to answer things once you've learned a little. Don't forget to register your nick with the Freenode nickserv 

## Reporting Kivy Issues
It's always possible you might find a bug that isn't your own fault! If you think you've found one in kivy, check out the [Contributing](https://kivy.org/docs/contribute.html) page at kivy.org. 
