# Rig Remote User Manual

This wiki page is what we have so far as a user manual for Rig Remote. The UI is pretty intuitive and the tool in general is simple.
_As the time of writing the snippets of code are correct, but this may slightly differ in the future._

## Running Rig Remote

If you are using Rig Remote from the git repository, Rig Remote is launched from the console with :

    python ./rig-remote.py

If you installed the EGG with:

    easy_install rig_remote-2.0-py2.7.egg

Then Rig Remote is launched from the console with :

    python /usr/local/bin/rig-remote.py

All the valid options are available requesting the help message :

    python ./rig-remote.py --help

    usage: rig-remote.py [-h] [--file ALTERNATE_CONFIG_FILE] [--verbose]

    Remote application that interacts with the rig using rigctl protocol. Gqrx
    partially implements rigctl since version 2.3

    optional arguments:
      -h, --help            show this help message and exit
      --file ALTERNATE_CONFIG_FILE, -f ALTERNATE_CONFIG_FILE
                            Overrides the default config file.
      --verbose, -v         Increase log verbosity.

    Please refer to: http://gqrx.dk/, http://gqrx.dk/doc/remote-control,
    http://sourceforge.net/apps/mediawiki/hamlib/index.php?title=Documentation
    Author: Rafael Marmelo <rafael@defying.me> Author: Simone Marzona Additional
    features: Tim Sweeney <mainetim@gail.com> License: MIT License Copyright (c)
    2014 Rafael Marmelo Copyright (c) 2015 Simone Marzona Copyright (c) 2016 Tim
    Sweeney



## A Brief Tour of Rig Remote's Display

There are two main areas:
### Bookmarks on the left.
A bookmark is a tuple of frequency, mode, and description. The mode and description can be empty.
Bookmarks can be created, removed, recalled. The information that constitutes a bookmark can be entered manually or fetched from the rig (except for the description; that must always be manually entered).
Bookmarks are saved as a csv file.

### Options panels on the right.
* Rig Configuration: This defines the tcp/ip address of the rig to control. This may be in either dotted-decimal format or a fully qualified domain name. The port number default is what gqrx uses, but may be any port number greater than 1024.

* Rig Control: The data entered here is used to create bookmarks, which in turn can be used to control the rig you are connecting to. Frequency is in hertz, and may contain commas to make things visually easier. Once a bookmark is added, the rig may be tuned to it by double-clicking on the bookmark in the list to the left. Data about the current frequency and mode the rig is tuned to can be retrieved by clicking the GET button. 

* Scanning Options: These are general options that define the behavior of Rig Remote while doing a scan. These options are used both while scanning bookmarks and frequency ranges.

 Signal Level is the minimum strength of a signal needed in order for Rig Remote to detect it.

 Delay is the amount of time Rig Remote stops once a signal has been detected, in seconds. Unless Wait has been checked, it will then resume scanning.

 Passes specifies the number of loops over the bookmarks/defined frequency range. Entering 0 here will cause Rig Remote to continuously loop until you hit the STOP button.

 Wait causes Rig Remote to wait indefinitely on an active signal until it is no longer detected. It then stays paused for the delay time specified above, and if no new signal is detected, it resumes scanning. This is available only in bookmark scanning. 

 Record causes the rig to record the audio from an active signal, if the hardware supports it. 

 Log causes all detected signals to be logged to a file, the name of which can be specified in the configuration file.

* Frequency scanning starts a scan on the defined frequency range tuning one frequency every interval. Frequencies are in kilohertz, and may contain commas. If you select auto-bookmark, then one bookmark for each active frequency will be added once the scan has ended.
* Bookmark scanning starts a scan with the frequencies listed in the bookmarks. A bookmark may be skipped by selecting it in the list and clicking the LOCK button. Bookmarks that are "locked out" will be highlighted in red. They may be unlocked by selecting and clicking LOCK again. 

* 0ptions: 

 Save-on-exit will save all the current parameters to the configuration file. Bookmarks are always saved, regardless of this setting. 
 
 Always-on-top keeps the Rig Remote window above any others. 

####Notes on entering data and parameters:

Rig Remote is fairly strict about what you can put in an entry field. If you enter something that Rig Remote can't work with, it will display a pop-up message and return you to the field to continue editing it. Sometimes you may be offered the option of using a default value instead.

##Configuration file

Rig Remote defaults to creating a configuration file in your home directory, as .rig-remote/rig-remote.conf (in Linux). That can be changed with the command line option shown above. In it you will find all the parameters listed above, plus the option to change the default log file name, in the form of parameter=value. If you delete a configuration option, Rig Remote will use the default value. 