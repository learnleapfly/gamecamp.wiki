This material was given as a mini-tutorial called *Setting Up your Development Environment* at the Pycon 2016 Sprints. It is also accessible through the URL http://bit.ly/sprint-setup. Please let us know (or just fix!) any errors or omissions. Thanks, and happy sprinting!

## Python Versions

These days, you have a choice between python 2.7 and python 3.5. Whenever possible, you should choose the latest python (as of this writing, python **3.5**). If this isn't possible, however, don't worry. Follow the directions below and you can easily and quickly switch between them. Or even use both. 

> **Note**: If you want to do kivy development, you need to choose either python 2.7 or python 3.4, which seems at odds with the above advice. Notice we said _whenever possible_. Kivy is one of those cases when you should use something different, which is a very good argument for using virtual environments (either via `conda` or `virtualenv`, as explained below).

## Modules

See http://python-packaging-user-guide.readthedocs.io/en/develop/installing/

A lot of python works like this:
```
 from coolproject import life_saving_code
```

But where do these modules come from, and how do we get them?

## Installing Modules from Source
Well, we could install them from source. This is often something like:

```
git checkout python_package
cd python_package
python setup.py install # or python setup.py install --user
```

Of course, you should ask yourself _Where does this install to?_

Another way would be to do a

```
python setup.py build
export PYTHONPATH=`pwd`:$PYTHONPATH
```

This is fine for the occasional module, but it quickly becomes tiresome. 

How do we install a python module without "compiling" something?

### Installing Modules from PyPI: pip
Originally, the answer was `easy_install`. This was a packaging tools that had the virtue of being shipped with python, and installed modules stored in a file format called _egg_. I say this just to be historically accurate. There is [no reason to use easy_install anymore](http://stackoverflow.com/questions/3220404/why-use-pip-over-easy-install).

The new hotness is a tool called pip. Pip also lets you install packages packaged in the new <code>wheel</code> format described in [PEP 427](https://www.python.org/dev/peps/pep-0427 PEP 427). If you really want to know, you can look here for the differences between [wheel and egg](http://python-packaging-user-guide.readthedocs.io/en/latest/wheel_egg/ wheel and egg).

### Installing Modules from Anaconda
There's a new kid on the block. It's called `conda`, and in a lot of cases, it is a vast improvement over both of these. Conda is aimed at scientific computing and data science, and is absolutely essential if your code has non-python depencies, but it's a fantastic packaging tool in its own right, and we think you should give it a try. 

```
 conda install packagename
```

The only real drawback of `conda` is that it may not have all the packages you need. But that's okay, because  *you can easily mix pip and conda*. Why would you do that? You'll see shortly, after we talk about Virtual Environments.

## Virtual Environments
There's an issue with modules. After a while, your installed modules become difficult to maintain. What's worse, you may need different versions of modules for different applications. The biggest example of this is python2 vs 3.

Wouldn't it be nice if you could create a clean, fresh python install for every different way that you use it?

Enter Virtual Environments.

virtualenv is a tool to create isolated Python environments. To install it, do a

```
 pip install virtualenv
```

To create a new environment
```
 cd path_to_workdir
 virtualenv my_env
```

or you can be explicit about your python interpreter:
```
 virtualenv -p /usr/bin/python2.7 my_env27
```

See what is installed:
```
 source my_env27/bin/activate
 which python
 pip list
 # ... do work
 deactivate
 which python
```
### Saving and Recreating your Environment
Letting others recreate your environment is very useful.

You can record the current set of dependencies with:

```
 pip freeze > requirements.txt
```

This file will contain a list of all the packages in your environment, and their associated version numbers. if you, or someone else needs to later re-create the environment, you can do a:

```
 pip install -r requirements.txt
```

### Conda virtual environments

Of course, anaconda has these too. **Warning** In Windows you'll need just ```activate``` instead of ```source activate```. 

```
 conda create -n data3 python=3.5
 source activate data3 
 conda install jupyter matplotlib seaborn numpy
 # ...  do work
 source deactivate
```
We could have combined the installation and creation lines as such:

```
 conda create -n data3 python=3.5 jupyter matplotlib seaborn numpy
```

What's more, you **can mix pip and conda in a conda virtualenv**. So you really don't have to choose between pip and conda. You can (and likely should) do both.