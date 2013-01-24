The branch structure is a simple Development->Testing->Production right now.

All initial code check-ins should go to Development, and merge into Testing when they are deemed complete.

Testing is then merged into the Master branch which acts as the Production line.  When we release a version, a new branch will be cloned from Master, such as v0.1.  That branch should be locked from any further changes.  Repeat for eternity, incrementing the version branches.