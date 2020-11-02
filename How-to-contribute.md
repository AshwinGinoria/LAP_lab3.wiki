# Getting Started

We are using Python3 for implementing the features and PyQT5 for creating the graphical user interface. PyQT5 is a cross-platform GUI toolkit implemented as a python plugin. It permits flexibility when dealing with GUI events. Moreover, it is easier to learn and results in a smoother codebase. You can always refer to google for your queries but here are some quick links to speed up your process:

**Installation:**

Here's a guide to [Python installation](https://realpython.com/installing-python)

If you have pip installed then skip to next step, If you do not have pip installed then install it using
```
python get-pip.py --no-index --find-links=/local/copies
```
or follow [this](https://pip.pypa.io/en/stable/installing/) for detailed steps. 

Once pip is installed Install the requirements using  
```
	pip install -r requirements.txt
```

Clone the repository using the [link](https://github.com/AshwinGinoria/LAP_lab3.git) or fork it from [here](https://github.com/AshwinGinoria/LAP_lab3) and start contributing (Assuming you already have git installed in your PC).

Now test if the code is working or not by opening the clone folder and running `python app.pyw`.

## Optional 
Since we use pep8 code style I recommend you install the black code formatter. It is a very easy to use formatting tool. You can Install black by 
` pip install black `. There are links to all the documentations and guides below that you can read to get better understanding of the tools and needs of this project.

**References:**

* [Python documentation](https://www.python.org/doc) 
* [PyQT5 documentation](https://www.riverbankcomputing.com/static/Docs/PyQt5/)
* [Why Black](https://www.mattlayman.com/blog/2018/python-code-black/)


## Reporting Bugs

Please post any bugs or issues at https://github.com/AshwinGinoria/LAP_lab3/issues. Before reporting any bug please check if your issue is related to some other open issue. 

## Submitting Patches

You can check out the open issues and unsolved bugs from https://github.com/AshwinGinoria/LAP_lab3/issues. If you feel you can solve them feel free to make a pull request. If you are new to open source you can follow the steps given below,

1. Fork the Repository
2. Clone the Repository, use

   ``` $ git clone https://github.com YOUR-USERNAME/YOUR-REPOSITORY ```

3. Make the changes in your local copy and commit them.
4. Push the changes to your forked repository, use

   ``` $ git push -u origin YOUR_BRANCH_NAME```

5. Create a pull request to the main repository
6. Make sure you resolve all the merge conflicts 

## Some Points to Improve your Patches.
1. Make sure to use meaningful and searchable variable names like `RefreshFileButton` instead of x or y.
2. Don't use names that can have multiple meanings.
2. Use pep8 coding Style. (Refer to [How to Set-Up Development Environment](https://github.com/AshwinGinoria/LAP_lab3/wiki/How-to-set-up-the-development-environment%3F) for more details on the Code Formatter we recommend)
3. Write detailed description when making a pull request to the main repository.
4. Add Enough comments explaining exactly what you want the code to do.