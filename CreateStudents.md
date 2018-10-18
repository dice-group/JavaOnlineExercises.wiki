### Generate passwords

To generate passwords for a list of users, you can use the script [generate-passwords.sh](https://github.com/dice-group/nbgraderutils/blob/master/scripts/generate-passwords.sh).  
As an input, it needs a CSV file with lines of the following structure:  
`universityId,first name,the surname,mail@example.com`

At Paderborn University, you can use the [PAUL Parser](https://github.com/dice-group/PaulParser) to create such a file. Use the configuration `-d ","` and `-t ifse`