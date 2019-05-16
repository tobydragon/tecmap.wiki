## Getting learning resources from a .txt file
* learning materials are either assessments or information
* all learning materials considered information should be prefaced by the word "Reading"
* all learning materials considered assessments should be prefaced by the word "Questions"
* every learning material should be separated by a newline (\n) character

## Tagging the learning resources
* assessments (strings) are only tagged by [TFIDF](https://github.com/phernandoe/TextParser/wiki/Term-Frequency-Inverse-Document-Frequency-(TFIDF))
* information (urls) are tagged by using bold words from the webpage and [TFIDF](https://github.com/phernandoe/TextParser/wiki/Term-Frequency-Inverse-Document-Frequency-(TFIDF))
   * the program only tags **learncpp** urls - other urls will be ignored
* learning materials will be outputted as objects into a JSON file
## Steps
1. Run TagLearningResourcesMain
2. Choose a **directory** to create the learning material objects from. 
   * This should be a directory containing .txt files in the correct format
3. Select whether or not TFIDF will be used to tag learncpp learning materials. If TFIDF is not selected, the urls will be tagged by using the bold words from the page.
4. Choose a **course number**, e.g. `Comp220`. 
   * Course number dictates where the output JSON file will reside 

### Example format

`Questions`

`What is a for loop?`

`Why is memory allocation important in complex projects?`

`Reading`

`https://www.learncpp.com/cpp-tutorial/13-a-first-look-at-variables-initialization-and-assignment/`

`http://www.geeksforgeeks.org/passing-by-pointer-vs-passing-by-reference-in-c/`