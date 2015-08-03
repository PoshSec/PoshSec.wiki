Start here for relevant information related to developing for PoshSec.

**Thank You!!!!**

First of all thank you for taking the time and wanting to contribute to PoshSec. We truely appreciate your hard work and are excited that you wanted to help out. Please read through the rest of this document before submitting a pull request.

**Pull Requests**

All pull requests are welcome. The primary developers for PoshSec will review and test your addition prior to merging. Please follow the coding guidelines that are outlined [here](https://github.com/PoshSec/PoshSec/wiki/Coding-Standards). In regards to coding style, as a project we try to adhere to the PowerShell Community's style guide. The guide can be found [here](https://github.com/PoshCode/PowerShellPracticeAndStyle).

**Unit Testing**

PoshSec utilizes the Pester Unit Testing framework for writing unit tests. Tests go into the Tests foler in the PoshSec.Tests.ps1 file. If you have any questions, feel free to reach out to @mwjcomputing for help with writing tests.

*Note: If a unit test can't be written for the code that you are submitting, file a issue so that we can track this.*

**Continous Integration**

PoshSec currently uses two CI servers. One on [AppVeyor](https://ci.appveyor.com/project/mwjcomputing/poshsec/branch/PoshSec) and one at [PowerShell.org](https://build.powershell.org/project.html?projectId=PoshSec&tab=projectOverview). We will be condencing into one server at a future date depending on needs. 