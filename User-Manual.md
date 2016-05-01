_this page is a draft_

# Rig Remote User Manual

This wiki page is what we have so far as a user manual for Rig Remote. The UI is pretty intuitive and the tool in general is simple.
_As the time of writing the snippets of code are correct, but this may slightly differ in the future._

## Running Rig Remote

Rig Remote is launched from the console with :

    python ./rig-remote.py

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

## Brief description of the UI configurations

There are two main areas:
### Bookmarks on the left.
A bookmark is a tuple of frequency, mode, and description. The mode and description can be empty.
Bookmarks can be created, removed, recalled. The information that constitutes a bookmark can be entered manually or fetched from the rig (except for the description; that must always be manually entered).
Bookmarks are saved as a csv file.

### Options panels on the right. There are different areas:
* rig configuration: This defines the tcp/ip address of the rig to control. This may be in either dotted-decimal format or a fully qualified domain name. The port number default is what gqrx uses, but may be any port number greater than 1024.
* rig control: The data entered here is used to create bookmarks, which in turn can be used to control the rig you are connecting to. Frequency is in hertz, and may contain commas to make things visually easier. Once a bookmark is added, the rig may be tuned to it by double-clicking on the bookmark in the list to the left. Data about the current frequency and mode the rig is tuned to can be retrieved by clicking the GET button. 
* scanning options: general options that defined the behavior of the tool while doing a scan. This options are taken in consideration both while scanning bookmarks and frequency ranges. Delay is the amount of time the tool waits for a signal on a tuned frequency. Signal is the intensity of the signal to be considered enough for stopping here for Delay time. Passes represent the amount of loops over the bookmarks/defined frequency range. Record: request the rig to record the audio from the tuned frequency. Log logs the operations to a file 
* Wait _to be updated_
* frequency scanning: starts a scan on the defined frequency range tuning one frequency every interval. It is possible to add a bookmark entry for any activity found on the tuned signal during the configured tuning delay.
* bookmark scanning: starts a scan with the frequencies listed in the bookmarks. The bookmarks that are selected are ignored. The scanning operations will take in consideration the scanning options configured.
* lock button: _to be updated_
* options: trivial...