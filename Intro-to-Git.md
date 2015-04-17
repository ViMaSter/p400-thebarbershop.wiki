SVN and Git have a lot in common. Both are a system for ***active* version control**. Just like services like Dropbox, OneDrive or Google Drive, they hold files and documents in sync. The only difference in **active** version control are hand-written logs by the users themselves.

If a document is changed and saved in a shared Google Drive folder, Google automatically [detects the changes and writes logs for them](http://i.vimaster.de/2015-04-15_14-46-10.png).  
Why this is bad? Because coders are bad at their job. Or designers tend to change things, that completely change the way the software will be used and therefor screw up (or invalidate) the way, the software has been written.  
Mostly that. Coders are infallible.

The complete truth is, that ever-changing-code (as it would be, if we'd use a service like Dropbox) would never be able to compile. There's always some bug in it - or a typo here and there, because that's part of programming, the same way, working with different layers in Photoshop, is part of digital painting.  
Changes in git or SVN are being made, reviewed and **then** uploaded. Every change has a reason and that reason is appended to the change itself. That allows for easier debugging, when a problem occurs and easier "blaming" of people. (Which is [an actual git-command](http://i.vimaster.de/2015-04-15_15-01-02.png), I'm not even kidding.)

**Next steps:** [Changes from SVN to Git](https://github.com/ViMaSter/p400-thebarbershop/wiki/Changes-from-SVN-to-git) / [Using git](https://github.com/ViMaSter/p400-thebarbershop/wiki/Using-git)