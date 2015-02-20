# Hello World example #

Like every language in the last fifty years, we begin with a Hello World! example.

## BPMN Design ##

1. Start with an application process.

2. Add a start event, script task, and end event to the diagram.

3. Attach a sequence flow from the start event to the script task.  Set the identifier to ""startDone".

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

This design, while runnable, has several limitations.  

1. The Activiti platform (located at [http://activiti.org](http://activiti.org)) uses proprietary tags to solve some of the XML format limitations of the BPMN specification.  

2. While inline scripting is available, the scripts must be in a format that is understood by a Java-based runtime.  Furthermore, it appears that a fair amount of Java coding is needed to make some of the more complex operations function properly.

3. The scripts themselves can have both conditional (if/then, while) and operational statements (set x, run function xyz()).  

4. Injecting values into the process requires both a proprietary tag and backend Java code.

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

** Listing 2.  Atomic Framework version of "Hello world" in XML **

Tasks are restricted from only modifying values and running functions.  Conditions are limited to comparison operations.  Conditions are separated from the task definition to allow multiple tasks to utilize the same condition.

## Using Speech Text ##

As a step further, suppose that a person has visual and/or motor disabilities.  Instead of being able to type in the above listing, the person could just use voice recognition to describe the above process.  An example script is shown in Listing 3.

    define process with name "Hello World"
        with stop event
            set start condition to “Task Done”
        add task with name “Display Greeting”
            set start condition to “Start Done”
            do print “Hello world!”
        add condition with name “Start Done”
            when start event is done
        add condition with name “Task Done”
            when task “Display Greeting” is done
    end

** Listing 3.  Atomic Framework version of "Hello World!" in English Text **

With speech text, this also opens up other possibilities.  The keywords above can be replaced with one or more equivalent terms.  For example, the keyword "define" could be replaced with "create" or abbreviated with "def".  

Or they could be replaced with terms in a different spoken language.  In French, the above spoken code may look like Listing 4.

    définir les processus avec le nom "Bonjour tout le monde"
        avec événement d'arrêt
            jeu condition de démarrage à la "Tâche Fait"
        d'ajouter la tâche avec le nom "voeux d'affichage"
            jeu condition de démarrage à la “Commencez Fait”
            exécuter imprimer "Bonjour tout le monde!"
        d'ajouter la condition aver le nom “Commencez Fait”
            lorsque l'événement de démarrage est fait
        d'ajouter la condition aver le nom “Tâche Fait”
            lorsque la tâche avec le nom "voeux d'affichage" est fait 
    fin

** Listing 4.  Atomic Framework version of "Hello World!" in French Text **

As it has become apparent, one designer can model a process using a BPMN diagram, be edited in speech text in any language, and have the changes appear in the diagram.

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

In other words, the native platform determines what the corresponding command is, not the designer.