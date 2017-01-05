[up](usageCookbook)

# cookbook: operating on a single org file

## getting ready

1.  open a terminal & cd into the folder where you put the script orgFixLinks.py

2.  if you installed a virtualenv, do a few steps in [virtualenv setup](virtualenvSetup)

## configuration files and settings inside orgFixLinks.py for [blacklisting](blacklisting)

## in terminal, enter a desired version of: `python -O orgFixLinks.py -uHdDl -f /home/username/Documents/myOrgFilename.org -N 1`

### explanation of required arguments

#### `-f /home/username/Documents/myOrgFilename.org`
`/home/username/Documents/myOrgFilename.org` is the file you want to process

#### `-N 1`
stop after 1 file

### explanation of optional arguments

#### [`-O`](skipAssert)

#### [`-u, --userFixesLinks`](userFixesLink)

#### [`-H, --addHeader`](addHeader)

#### [`-d, --debug`](debugMode)

#### [`-D, --dryRun`](dryRunMode)

#### [`-l, --showLog`](showLog)

