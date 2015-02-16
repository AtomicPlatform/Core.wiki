The Atomic Framework Platform follows a complementary design pattern.

# Core Elements #

## Value ##
A value holds information used in an application process.  This information stored ranges from a primitive type (such as a number, string, or yes/no value) to collections with an optional key for each entry.  Values are assigned to a task, which can edit the information stored in that value.  Other tasks can reference the value and edit the information as well.  However, only one task can edit a value within a specific time slice.  Future versions of the core libraries will predict and prevent an application process from having this condition.

By default, values are limited in scope to the task visibility scope.  In other words, a task value can only be seen by other tasks at the same level.  The parent level can hold a reference to the value, making it available to other task levels.

## Task ##
A task is responsible for updating information in a value.  A task is started when a certain condition is met, and continues to run during each time slice until a stop condition is met.  Future versions of the core libraries will analyze and prevent tasks without a stop condition that will never be triggered.  A run function defines what happens when the task is active.  

This function only changes information in values and does not contain conditional code, which is handled in the start condition.  A run function only has access to the task's values associated to the function. A run function can either block, requiring completion during a specific time slice, or span multiple time slices for time-consuming operations.  By default, a task will stop after its run function completes.

## Condition ##
A condition is responsible for analyzing the current state of the process and determining if the associated task should start or stop.  Conditions do not update information in values. 

Four types of specific conditions exist in the Atomic Platform:
* Task condition - evaluates the state of the task attached to the condition
* Value condition - evaluates the content of the value attached to the condition
* Rule condition - evaluates how many conditions attached to the rule are met
* Sequenced condition - evaluates if a series of conditions are met over multiple time slices

## Function ##
A function is defined in an external library that can be portable.  Future versions will support inline run functions that can be compiled into a native platform library of your choice, which will also enable the distribution of native libraries as needed without rewriting code.

## Application Process ##
An application process contains a start event, stop event, and optionally other events.  When a process is loaded, the start event is triggered; conversely, when a process is unloaded the stop event is triggered.  An event is a task with a start and stop condition.

A typical optional task would include a form submission, UI button press, or service request package to process.

# Related Elements #
While application processes can be composed of just the elements above, the following useful elements allow for better encapsulation.

## Activity ##
An activity groups multiple tasks into a single task for visibility purposes.  At least one task within the activity shares the start condition of the activity.  Conversely, the stop condition of the activity is associated with at least one stop condition of a task in the activity.  An activity can hold value references from an internal task, allowing sharing with other tasks or activities in the same visibility level.

## View ##
A value that converts information into a specific data type, like from a number to a string.  This allows for functions to have the information in a usable format without the need for explicit conversion.  

A view is also used to pull a specific element out of a collection using either an index value or a key value. So to iterate over a list, the index/key value is modified to obtain a value in the collection.