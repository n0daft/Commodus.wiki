With MySQL being very popular it is likely one uses the database in its own projects. Below are some tipps and best practices I came across regarding the usage of MySQL within a Java environment.

## The try-with-resources Statement
Java 7 brought us the try-with-resource statement. To my surprise it is not that popular in conjunction with MySQL (at least there are few Google hits on the topic). In my opinion however, it greatly enhances code readability and avoids boiler plate code. Let's have a look how. 

Consider the following example.

```
public static int getCorpusSize() {
    int result = -1;
    Connection connection = null;
    PreparedStatement statement= null;
    ResultSet resultSet = null;
    
    String query = "SELECT size FROM " + corpusSizeTable;
    
    try {
        connection = DbConnection.getConnection();
        statement = connection.prepareStatement(query);
	resultSet = statement.executeQuery();

        result = resultSet.next() ? resultSet.getInt("size") : -1;
    } catch (SQLException e) {
	LOGGER.error("Exception while trying to get corpus size.", e);
    } finally {
        try {
            if (resultSet != null) {
                resultSet.close();
            }

            if (statement != null) {
               statement.close();
            }

            if (connect != null) {
               connect.close();
            }
        } catch (Exception e) {
           // Do something.
        }
    }
    return result;
}
```

Recognize the above code? If you have worked with MySQL and Java before you most certainly do. The ugly part is the closing of the resultset, the statement and the connection. However, it's really important that this is done in order to avoid any resource leaks. Now what can be done with that rather formidable code?

### Try-with-resources statement to the help!

The try-with-resource statement was introduced in Java 7 and allows us to define one or more resources within a try statement. Resources in such a try statement will automatically get closed if the try block is finished or an Exception is thrown. Below example shows the previous code snippet with the usage of the try-with statement.

```
public static int getCorpusSize() {
	int result = -1;

	String query = "SELECT size FROM " + corpusSizeTable;
	try (Connection connection = DbConnection.getConnection();
			PreparedStatement statement = connection.prepareStatement(query);
			ResultSet resultSet = statement.executeQuery();) {

		result = resultSet.next() ? resultSet.getInt("size") : -1;
	} catch (SQLException e) {
		LOGGER.error("Exception while trying to get corpus size.", e);
	}
	return result;
}
```

As you might noticed the three resources (Connection, PreparedStatement and Resultset) are defined after the try in brackets (). Each ressource needs to be separated with a semicolon. After that they can be used within the try block as shown in the example. Pretty neat. However, the try-with statement from Java comes with a flaw which is small yet can cause great headaches:

Each ressource needs to be declared as a local variable. Even if they don't get used in the try block, which is why it is not as beautiful as in C# where this is not required. So what about the headache? Let me show you:

```
public static int getCorpusSize() {
	int result = -1;

	String query = "SELECT size FROM " + corpusSizeTable;
	try (PreparedStatement statement = DbConnection.getConnection().prepareStatement(query);
			ResultSet resultSet = statement.executeQuery();) {

		result = resultSet.next() ? resultSet.getInt("size") : -1;
	} catch (SQLException e) {
		LOGGER.error("Exception while trying to get corpus size.", e);
	}
	return result;
}
```
The above example is the same as before with a small change; the PreparedStatement gets created by a chained method call. The Connection is no more defined as a local variable which leads to fact that the resource Connection will not get closed. Neither when the try block finishes normally nor when an exception is thrown, wich in my case caused a TooManyConnectionsException. So remember: declare each ressource a local variable.