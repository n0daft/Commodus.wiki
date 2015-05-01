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


Recognize the above code? If you have worked with MySQL and Java before you most certainly do. The ugly part is the closing of the resultset, the statement and the connection. However, it's really important that this is done in order to avoid any resource leaks. 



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



For all these reasons I recommend to use the try-with-resource statement.