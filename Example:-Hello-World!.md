Like every language in the last fifty years, we begin with a Hello World! example.

## BPMN Design ##

1. Start with an application process.

2. Add a start event, script task, and end event to the diagram.

3. Attach a sequence flow from the start event to the script task.  Set the identifier to "startDone".

4. Attach a sequence flow from the script task to the end event.  Set the identifier to "taskDone".

5. On the script task:
   * Set the name to "Display Message". 
   * Set the script format to "JavaScript".
   * Set the script content to "document.println('Hello world!');"

The end result is shown below in Figure 1.

![BPMN diagram of the Hello World Process](https://github.com/AtomicPlatform/Core/wiki/images/HelloWorldBPMN.png)

**Figure 1.  BPMN diagram of "Hello World!"**

The BPMN diagram in XML format is shown in Listing 1.

    <?xml version="1.0" encoding="utf-8"?>
    <definitions id="definitions"
        targetNamespace="http://activiti.org/bpmn20"
        xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL">
      
        <process id="hello_world" name="Hello World">
	    <startEvent id="_start" />
	    <endEvent id="_stop" />
		<scriptTask id="display_greeting" 
                            name="Display Greeting" scriptFormat="JavaScript">
		    <script>
			document.writeln('Hello World!');
		    </script>
		</scriptTask>
	    <sequenceFlow id="startDone" sourceRef="_start" targetRef="display_greeting" />
	    <sequenceFlow id="taskDone" sourceRef="display_greeting" targetRef="_stop" />
	</process>
    </definitions>

**Listing 1. BPMN Diagram in XML Format**

This design, while runnable, makes the following assumptions:  

1. Task conditions are implicitly implied using sequence flows.

2. The scripting language is explicitly set and requires both expertise in the scripting language and an external DLL to parse and execute the script.

3. The scripting language permits both conditional (`if/then/else`, `while`) and executable code (`set x = 4`, `run function xyz()`).  Permitting conditional logic will cause logic not fully captured in the diagram.

## The Atomic Platform Method ##

Instead of relying on a sequence flow to indicate the task order, the Atomic Framework considers each task as having a start condition and a stop condition.  Every process already has a start event and a stop (end) event.  The design approach would look something like this:

1. Add a task to the process called "Display Message".  Assign the start condition to be met when the start event is done.

2. With the stop event, assign the start condition to be met when the task is done.

3. On the task, assign the script to display the "Hello world!" greeting.

This is represented in XML format in Listing 2.

    <?xml version="1.0" encoding="utf-8"?>
    <atomic:app xmlns:atomic="http://www.atomicplatform.com/Process">
        <process id="hello_world" name="Hello World" />
        <stopEvent id="_stop">
            <startOnCondition id="task_done" />
        </stopEvent>
        <tasks>
            <task id="display_greeting" name="Display Greeting">
                <startOnCondition id="start_done" />
                <runScript>print "Hello world!"</runScript>
            </task>
        </tasks>
       <conditions>
           <taskCondition id="start_done" name="Start Done" task="_start" state="Done" />
           <taskCondition id="task_done" name="Task Done" task="display_greeting" state="Done" />
       </conditions>
    /atomic:app>

**Listing 2.  Atomic Framework version of "Hello world" in XML**

Tasks are restricted from only modifying values and running functions.  Conditions are limited to comparison operations.  Conditions are separated from the task definition to allow multiple tasks to utilize the same condition.