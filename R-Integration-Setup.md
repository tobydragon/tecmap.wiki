Assume Homebrew and Java are installed

**Install R from command line**

    brew tap homebrew/science

    brew install Caskroom/cask/xquartz

    brew install r

**In Java, add RCaller to libraries**
   
    Project Structure -> Libraries
   
    Add from Maven com.github.jbytecode:RCaller:3.0
   
On Mac, the below code must be implemented before using `RCode.create()` methods within functions

`RCallerOptions options = RCallerOptions.create("/usr/local/Cellar/r/3.4.0_1/bin/Rscript", Globals.R_current, FailurePolicy.RETRY_5, Long.MAX_VALUE, 100, RProcessStartUpOptions.create());`

`RCaller rCaller = RCaller.create(options);`