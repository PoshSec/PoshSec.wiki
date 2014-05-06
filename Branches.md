### Current Branch Structure
* PoshSec - Current Main Branch
* 1.0 - Release 1.0
* 0.2.0 - Release 0.2.0
* 0.1.5 - Release 0.1.5
* 0.1.0 - Release 0.1.0
* Testing - Testing branch. Updated when development is done for upcoming release
* Development - Development branch. Updated as pull requests come in from development team and community.

### Maintaining the branches

The branch structure is a simple Development->Testing->PoshSec right now.

All initial code check-ins should go to Development, and merge into Testing when they are deemed complete.

Testing is then merged into the PoshSec branch which acts as the Production line.  When we release a version, a new branch will be cloned from Master, such as v0.1.  That branch should be locked from any further changes.  Repeat for eternity, increment the version branches.