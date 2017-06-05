- Install IntelliJ
- Clone this project
- Add necessary libraries 
  - In intelliJ, Go to File --> Project Structure
  - Under libraries (left), click the + icon (top center), choose "from Maven"
  - Add the following libraries:
  - ![librariesList](https://cloud.githubusercontent.com/assets/6741052/26793059/8fc6e45c-49ea-11e7-8b2d-d5fb5a15aa81.png)
- Create an empty directory at: out --> test --> sampleoutput
- Set up JUnit run configuration to run all unit tests
  - Run --> Edit Configurations
  - + (top left) --> JUnit
  - Name it "All Tests"
  - "Test Kind" dropdown --> "All in package"

Running this configuration should now show the results of all unit tests