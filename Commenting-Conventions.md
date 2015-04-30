#Commenting Conventions
Comments are important. They explain complicated code and make it more understandable. Of course there has to be an adequate amount of comments. However the right amount of comments is nothing one can just fix. Common sense is required.

##Java Doc
Classes and public methods shall get commented by the Java Doc conventions.
See [Java Doc Documentation](http://www.oracle.com/technetwork/articles/java/index-137868.html) for more information.

###Classes
The Java Doc for classes should roughly describe what the class does as in the following example.

```
/**
 * Serves as an access point for the database connection.
 * 
 * @author Eric Neher
 *
 */
public class DbConnection {
...
}
```

###Public Methods
The Java Doc for public methods should describe what the method does, what it returns (is not void) and what could go wrong. Sentences in the general description start with a capital letter and end with a dot. Parameter-, return- and throw-descriptors start with a lower letter and do not end with a dot. See below example.

```
/**
* Opens a <code>Connection</code> to the specified database and returns it.
* 
* @return a <code>Connection</code> to the specified database or null if something went wrong
*/
public static Connection getConnection() {
...
}
```

##Inline Comments
Inline comments should in general be kept short. The most important part however is never to use multi-line comments for inline commenting. This is due to the fact that java does not allow nested multi-line comments. The following example would therefore cause a syntax error.
```
/* A comment looks like

   /* This is a comment */

   blah blah blah

 */
```
If inline comments are only written with single-line comments, this problem is avoided.
For more information see [Using the Right Comment in Java](http://javadude.com/articles/comments.html)

###Multi-line Comments
Multi-line comments should be created by using the standard java multi-line comment syntax /* */.
As mentioned above, they should only be used to comment out code.

###Single-line Comments
Single-line comments should be created by using the standard java single-line comment syntax //.
The Comment should start with a capital letter and end with a dot. See example below.
```
try {
    // This will load the MySQL driver, each DB has its own driver.
    Class.forName(JDBC_DRIVER);

    // Setup the connection with the DB.
    connection = DriverManager.getConnection(DB_URL, USER, PASS);
}
```