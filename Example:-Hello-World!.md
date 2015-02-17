# Hello World example #

Like every language in the last fifty years, we begin with a Hello World! example.

## Design ##

1. Start with an application process.

2. Set the stop event's start condition to the start event's stop condition.

3. To the start event, add a value called "output stream".

4. To the start event, set the run function to print "Hello, World!" to the value "output stream".

## Process Description ##

The Business Process Modeling Notation (BPMN) diagram is shown below.

![BPMN diagram of the Hello World Process](https://github.com/AtomicPlatform/Core/wiki/images/HelloWorldBPMN.png)

The C# source is shown in Listing 1.

    using Atomic.Core;
    namespace Atomic.Samples {
        public class HelloWorld : AtomicProcess {
            public HelloWorld() {
                StartEvent.Values = new IValue[] { new AtomicValue() { Name = "outputStream" } };
                StartEvent.RunFunction = HelloWorldFunctions.DisplayHelloMessage;

                StopEvent.StartCondition = new TaskCondition() {
                    Task = StartEvent,
                    MetFunction = CoreFunctions.TaskDone
                };
            }
        }
    }
**Listing 1. C# code sample**

As shown above, a value is added to the start event and the run function is set to displaying the hello world message.  The stop function's start event is triggered when the start event is completed.

The code above can be represented using the XML same shown in Listing 2.

    <?xml version="1.0" encoding="utf-8"?>
    <atomic:app xmlns:atomic="http://www.atomicplatform.com/Process">
      <process name="HelloWorld" startEvent="11404313" stopEvent="52727599" />
      <conditions>
        <condition id="14303791" name="Stop Event - Start" function="30880833" task="11404313" />
      </conditions>
      <tasks>
        <task id="11404313" name="Start Process" values="23264094" function="49584532" />
        <task id="52727599" name="Stop Process" startCondition="14303791" />
      </tasks>
      <values>
        <value id="23264094" name="outputStream" value="null" />
      </values>
      <functions>
        <function id="49584532" methodName="DisplayHelloMessage" assemblyName="Atomic.Samples">
          <className>Atomic.Samples.HelloWorldFunctions, Atomic.Samples, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</className>
        </function>
        <function id="30880833" methodName="TaskDone" assemblyName="Atomic.Core">
          <className>Atomic.Core.CoreFunctions, Atomic.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</className>
        </function>
      </functions>
    </atomic:app>
**Listing 2. XML Source**

As shown above, the application process contains a **process** tag to describe the process attributes, followed by a group of **condition**, **task**, **value**, and **function** descriptions.  Each item is connected using id references.

Also, note that the function entries contain specific information for connecting to the compiled function library.

The function library used is shown in Listing 3. 

    using System.IO;
    using System.Linq;
    using Atomic.Core;

    namespace Atomic.Samples {
        static public class HelloWorldFunctions {
            static public void DisplayHelloMessage(ITask task) {
                // get output stream
                IValue streamValue = task.Values.Where(x => x.Name == "outputStream").First();
                string message = "Hello World!";

                if (streamValue.Value is TextWriter) {
                    TextWriter writer = (TextWriter)streamValue.Value;
                    writer.WriteLine(message);
                } else if (streamValue.Value is Stream) {
                    StreamWriter writer = new StreamWriter((Stream)streamValue.Value);
                    writer.WriteLine(message);
                }
            }
        }
    }
**Listing 3.  Function library**

In the function library, the output stream can either be a **TextWriter**, provided by a desktop console, or a **Stream** from an HTML GET/POST request.
