# Updated short and sweet, on a mac with homebrew
- Install R, open and install packages:
  - `brew install r`
  - `r`
  - `install.packages("sem")`
  - `install.packages("semPlot")`
  - `install.packages("stringr")`
  - `install.packages("readr")`
  - `q()`
- Add library RCaller to IntelliJ:
  - Project Structure -> Libraries -> add from Maven:
  - `com.github.jbytecode:RCaller:3.0`

# Old Long version with details
- on a mac using homewbrew (supposedly don't need first two anymore):
    - `brew tap homebrew/science`
    - `brew install Caskroom/cask/xquartz`
    - `brew install r`

**Add packages to R**
The sem package is a package that allows for structural equation models which is used commonly for setting up for graphing variables that are linked together. This allows for methods such as specifyModel() to work.
The semPlot package can create graphs from structural equation models. Methods used from this package include semPaths() and PathDiagram()
  
  - Through GUI:
    - R application > Packages & Data > Package Installer
    - Search for and select 'sem' and 'semPlot'
    - Check the box "Install Dependencies"
    - Select "Install Selected"

    

**In Java, add RCaller to libraries**
   
    Project Structure -> Libraries
   
    Add from Maven com.github.jbytecode:RCaller:3.0
 
# Using  
In order for both Mac and Windows to run RCaller properly, all functions must start with the code below before using `RCode.create()` methods within functions (until a dependency is created).

`RCaller rCaller;`
        
`if(Globals.isWindows() == false) {`
            
`RCallerOptions options = RCallerOptions.create("/usr/local/Cellar/r/3.4.0_1/bin/Rscript", Globals.R_current, FailurePolicy.RETRY_5, Long.MAX_VALUE, 100, RProcessStartUpOptions.create());`
            
`rCaller = RCaller.create(options);`
        
`}else {`
            
`rCaller  = RCaller.create();`
        
`}`