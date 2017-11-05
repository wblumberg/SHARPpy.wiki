Welcome to the SHARPpy wiki (for this fork)!

Going to be working on two tasks:

1.) Upgrading SHARPpy to work with PySide2

2.) Adding code to support the use of the RDJ 2008 wetlift() into SHARPy.

As of 11/4/2017, running the Picker does not cause any seg faults on exit, but if SPCWindow is opened, there is a seg fault on exit of the program.  This occurs in full_gui.exitApp() on the self.close() function.  I have no idea why.

I'm using Numpy 1.11.1 and PySide2 2.0.0_dev0.

