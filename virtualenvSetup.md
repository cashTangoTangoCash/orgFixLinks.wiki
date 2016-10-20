#recommended: virtualenv

<http://docs.python-guide.org/en/latest/dev/virtualenvs/>

[I](origDevBackground.md) haven't spent much time trying to understand
virtualenv.  [I](origDevBackground.md) got the impression that it establishes a
local Python installation that remains frozen in time so your script will not
stop working due to system-wide updates to Python or whatever else you install
in the virtual environment.  The idea of never having to update my Python script
seems attractive.

The workflow [I](origDevBackground.md) found is:


##first time setup

1.  cd into directory where you want a virtual environment

2.  `virtualenv env`

3.  `.env/bin/activate`

4.  `sudo apt-get install libffi-dev libssl-dev`

5.  `pip install requests[security]`

6.  recommended for developing this script: `pip install ipython`

7.  recommended for developing this script: `pip install pudb`
Script has a command line flag that results in python attempting to run pudb, a
debugger


##every time afterwards

1.  cd into the directory where you created a virtual environment

2.  `.env/bin/activate`
