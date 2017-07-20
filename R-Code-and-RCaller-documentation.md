RCaller is a library that can be imported from Maven. This allows for RScripts and RCode to be run inside Java. The RCaller object must be initiated differently depending on what machine is running. The code below can be used in a function to create RCaller accordingly: 

`RCaller rCaller;

if(Globals.isWindows() == false) {

RCallerOptions options = RCallerOptions.create("/usr/local/Cellar/r/3.4.0_1/bin/Rscript", Globals.R_current, FailurePolicy.RETRY_5, Long.MAX_VALUE, 100, RProcessStartUpOptions.create());

rCaller = RCaller.create(options);

}else {

rCaller = RCaller.create();

}`

An RCode object must be created as well and is used to store all the code that is written in R.
`RCode code = RCode.create();`
RCode methods allow to add RCode or send Java variables into R.

`code.addRCode()` to add RCode

`code.addInt()` to add an existing Java variable to R. replacing "Int" with a "double" will allow to add a double, etc.

All R Code is written as a string within.

When returning a value(s) back to Java, the following code is needed: 

`rCaller.setRCode(code);
        rCaller.runAndReturnResult("returnVariable");
        double[] result = rCaller.getParser().getAsDoubleArray("returnVariable");`

code = name of RCode variable

"returnVaribale" = name of variable in R to be returned to Java.
getAsDoubleArray() will need to be adjusted to whatever type needs to be returned, however, primitive variables cannot be returned so if you want a single value returned, it will be received as the first index of an array.