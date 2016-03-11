## Bugs, Findings and Small Debugging HowTo

Found a bug. Good -- yes, seriously! In the end it'll make testssl.sh better. You have three choices if you want to help.

* file a simple bug report
* provide extended debugging info for others
* debug yourself

### file a proper bug report

* containing an ip address, testssl.sh version, openssl version and operating system, so that we can reproduce the error. If you're hesitant to publicly advertise the IP address, use my mail address in the script.

Without those information I'll likely close the issue.


### provide extended debugging output for others

* Run the section where the problem is (see ``--help``): ``script -c "bash -vx testssl.sh <optionfortherightsection>
* Run the whole script with ``--debug=1 --log``. Tar -cvzf mydebug.tgz /tmp/ssltester.<randomstring> <nameoflogfile>


### debug yourself

YMMV, this is just a hint.

* spot the section where the bug is 
* edit the script and put **after** the section an ``exit 0``
* switch on debugging either by 
  * editing the program and add before a ``set -x``, run the section of the script
  * run the script with ``bash -vx testssl.sh <<optionfortherightsection>>``

If you spotted a problem the easiest thing is 