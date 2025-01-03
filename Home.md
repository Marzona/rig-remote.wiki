# Welcome to the Rig Remote wiki!

[[https://github.com/Marzona/rig-remote/blob/master/screenshots/main-window.png|alt=rig-remote ui]]

Brief introduction of Rig Remote:

* Threaded scanning of bookmarks or frequency blocks, in "police scanner" fashion.
* Selectable infinite or limited passes.
* Selectable fixed pause on signal detection, or "wait on signal", where the scan will pause on a detected signal until the frequency is clear for a specified time.
* Lockout of selected bookmarks.
* Selectable logging of scanning activity to a file.
* On-the-fly updates of scanning parameters during active scan operation.
* Additional user input validation checks and validation of config and bookmark files.
* Import and export features for bookmarks (now supports cqrx and rig-remote formats only)
* Control 2 rigs : tune/bookmark and scan on 2 rigs. The main use case is: tune a full duplex communication, scan/monitor a frequency range in "background" while tuning the interesting frequencies on the other one.
* Keep in sync 2 rigs: use one as a panadapter (like Gqrx) and another one for reading the tuned frequency from.

## **Important notes**

* found some time and resumed working on rig-remote on 2 fronts : migration to python3 and some major code refactoring and developing a new QT based UI, for the UI credit and thanks goes to dmfilho!

## Licensing ##

Rig Remote is released under MIT License and provided under a best effort approach.

Other references:

mailing list: https://groups.google.com/forum/#!forum/rig-remote

Rig Remote releases: https://github.com/Marzona/rig-remote/releases

Our defined Milestones: https://github.com/Marzona/rig-remote/milestones

Pypi package page: https://pypi.python.org/pypi/rig-remote

On-line manual and contribution rules: https://github.com/Marzona/rig-remote/wiki
