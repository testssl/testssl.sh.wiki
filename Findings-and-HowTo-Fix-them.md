## Findings and HowTo Fix'em

### provide debugging output for others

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