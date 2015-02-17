# Hello World example #

Like every language in the last fifty years, we begin with a Hello World! example.

## Design ##

1. Start with an application process.

2. Set the stop event's start condition to the start event's stop condition.

3. To the start event, add a value called "output stream".

4. To the start event, set the run function to print "Hello, World!" to the value "output stream".

## Process Description ##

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

Listing 1. C# code sample

    <?xml version="1.0" encoding="utf-8"?>
    <atomic:app xmlns:atomic="http://www.atomicplatform.com/Process">
      <process name="HelloWorld" startEvent="11404313" stopEvent="52727599" />
      <conditions>
        <condition id="17654054" name="Start Event - Stop" function="19699911" task="11404313" />
        <condition id="14303791" name="Stop Event - Start" function="30880833" task="11404313" />
        <condition id="51393439" name="Stop Event - Stop" function="19699911" task="52727599" />
      </conditions>
      <tasks>
        <task id="11404313" name="Start Process" values="23264094" stopCondition="17654054" function="49584532" />
        <task id="52727599" name="Stop Process" startCondition="14303791" stopCondition="51393439" function="2389992" />
      </tasks>
      <values>
        <value id="23264094" name="outputStream" value="null" />
      </values>
      <functions>
        <function id="19699911" methodName="TaskRunCompleted" assemblyName="Atomic.Core">
          <className>Atomic.Core.CoreFunctions, Atomic.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</className>
        </function>
        <function id="49584532" methodName="DisplayHelloMessage" assemblyName="Atomic.Samples">
          <className>Atomic.Samples.HelloWorldFunctions, Atomic.Samples, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</className>
        </function>
        <function id="30880833" methodName="TaskDone" assemblyName="Atomic.Core">
          <className>Atomic.Core.CoreFunctions, Atomic.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</className>
        </function>
        <function id="2389992" methodName="DefaultRunFunction" assemblyName="Atomic.Core">
          <className>Atomic.Core.CoreFunctions, Atomic.Core, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null</className>
        </function>
      </functions>
    </atomic:app>