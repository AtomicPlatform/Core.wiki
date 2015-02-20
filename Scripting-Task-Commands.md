## Atomic Framework Scripting Language ##

The framework scripting borrows heavily from the original BASIC specification from the 1960s.  It lends itself well to conversational text and does not contain parenthesis, curly braces, brackets, and semi-colons.  Being platform agnostic allows for a runtime engine on a specific platform to convert the instruction into a native version.  For example, here are some common translations to the example command.

### Atomic command ###
    print "Hello World!"
### C# ###
    static public void DisplayGreeting() {
        Console.WriteLine("Hello World!");
    }
### Java ###
    static public void DisplayGreeting() {
        System.out.println("Hello World");
    }
### Javascript ###
    <script language="text/javascript">
        document.writeln('Hello World');
    </script>

This is in start contrast to other runtime engines, such as [Activiti](http://activiti.org), which have an expectation of a Java-based scripting language.  A DLL is required to provide the parser, and some native coding may be required to fully realize the script content.