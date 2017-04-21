# Rig Remote F.A.Q. page

## Rig Remote is misbehaving, what can I do ?

1. Search on the mailing list archives if the same behavior is already reported. Ideally if it is a bug we have an issue on github for addressing it.
2. Check on the issues pages, look for issues labeled as _bugs_: https://goo.gl/npHuH4 or the issues labeled as _feature request_ https://goo.gl/ZJS9f1

At this point you need to inform us of a new unexpected behavior. Here is what we would like:

1. if possible, try to reproduce the problem running Rig Remote from the console with the _-v_ flag
2. capture the backtrace, if any, that Rig Remote is providing to you
3. Create an issue on GitHub at https://tinyurl.com/lnzdyc7 and provide us the platform/OS you are using, rig (software or hardware) you are using, the hardware (RaspberryPy, x86, ARM, other) you are using.
4. Moreover, if your rig-remote release provides config_checker.py, please execute python ./config_checker.py -d and paste the output in the issue.

## I want the feature X to be included in Rig Remote, what can I do ?

1. check in the mailing list archive if there is already a similar request.
2. check on the issues labeled as _feature request_ if there is something similar: https://goo.gl/ZJS9f1
3. post a message in the mailing list

## I want to get involved in the development of Rig Remote. How can I contribute ?
First of all, thanks a lot.

1. pickup an issue labeled as _help requested_ : https://goo.gl/p43XhM
2. follow the hints described  [here](../wiki/Contribute) on how to contribute.

## What platforms/OS are supported ?
[Take a look at this wiki page](../wiki/Supported-Platforms)

## I'm contributing, how can I run the unit tests?

    python setup.py test

or
     python -m pytest  --cov-report term-missing --cov-config ~/.coveragerc --cov ./rig_remote

## I want to stay tuned with Rig Remote, is there a mailing list/forum/other?

Yes, there is a mailing list, here is the link: https://groups.google.com/forum/#!forum/rig-remote.

We use the list for getting in touch with the community of users. Feel free to subscribe and search on the mailing list for known issues, bugs and for reporting feedback and comments.

## How can I get the code?

There are various options:

1. you can git clone this repository

2. you can get the tarball of one release from github https://github.com/Marzona/rig-remote/releases

3. you can install through easy_install from https://pypi.python.org/pypi/rig-remote/$(release_number)

## Where can I find some info regarding RigCTL?

Here you are:

https://manned.org/rigctl/e8026f22

https://manned.org/rigctl.1
