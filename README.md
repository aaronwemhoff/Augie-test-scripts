Augie test scripts
Includes tests for 

To extract in Linux, type tar xvzf test-augie.tar.gz.

To run, simply type perl test-augie.pl to get a list of commands. In general, do the following:
1. perl test-augie.pl -send (this sends a series of jobs for running)
3. perl test-augie.pl -gather (this gathers data from the completed jobs, check for pass/fail notifications)
4. perl test-augie.pl -clean (clean up unused files)

