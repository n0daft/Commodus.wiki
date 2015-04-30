## SLF4J
As proper logging can help understand what's going on at runtime or even what's not going for that matter. This is why logging is important. The Simple Logging Facade for Java (SLF4J) is a neat logging API which makes the code independent of any particular logging library. Therefore, SLF4J should be used in every bigger project.

Since SLF4J is only a facade we also need an implementation. As successor of the well established Log4J I use Logback as logging framework.

For more information see [10 Tips for Proper Application Logging](http://www.javacodegeeks.com/2011/01/10-tips-proper-application-logging.html)