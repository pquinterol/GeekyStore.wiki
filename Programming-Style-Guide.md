In this documents, we define the programming style used for GeekyStore.

## Style Standard Used

The style we have selected is [PEAR](https://pear.php.net/manual/en/standards.php). It's a standarized PHP programming style and as such, it has many tools that makes it easy to check your code agaist PEAR. The tool used for this purpose is [PHP Code Sniffer](https://github.com/squizlabs/PHP_CodeSniffer) that uses it by default.

All naming must use the camel case style.

## Indications
1. 
* **Conditionals:** Conditionals should be written as follows:\n
`CONDITIONAL (Condition)
{
    //Your code inside if/elseif statement
} 
CONDITIONAL {
    //Your code inside else statement
}`
2. 
* **Loops:** Loops should be written as follows:
`LOOP (Condition)
{
    //Your code inside the loop statement
}`
3. 
* **Classes:** Classes must be nouns representative of the actual object that it will simulate and be written as follows:
`CLASS name
{
    //Your code inside the class statement
}`
4. 
* **Methods:** Methods must be verbs representative of the actual object that it will simulate, it might have its visibility defined and be written as follows:
`VISIBILITY FUNCTION name
{
    //Your code inside the method statement
}`
5. 
* **Variables:** variabes must be a noun representative of the actual variable that it will represent, end always with semicolon and be written as follows:
`$variableName = statement;`

## NOTE
Remember to read the PEAR documentation for more information about the style used. You can read it in [here](https://pear.php.net/manual/en/standards.php)