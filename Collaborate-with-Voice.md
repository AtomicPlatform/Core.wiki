## Using Speech Text ##

As a step further, suppose that a person has visual and/or motor disabilities.  Instead of being able to type in the above listing, the person could just use voice recognition to describe the above process.  An example script is shown in Listing 1.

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

**Listing 1.  Atomic Framework version of "Hello World!" in English **

With speech text, this also opens up other possibilities.  The keywords above can be replaced with one or more equivalent terms.  For example, the keyword "define" could be replaced with "create" or abbreviated with "def".  

Or they could be replaced with terms in a different spoken language.  In French, the above spoken code may look like Listing 2.

    définir les processus avec le nom "Hello World"
        avec événement d'arrêt
            jeu condition de démarrage à la "Task Done"
        d'ajouter la tâche avec le nom "Display Greeting"
            jeu condition de démarrage à la “Start Done”
            exécuter imprimer "Hello World!"
        d'ajouter la condition aver le nom “Start Done”
            lorsque l'événement de démarrage est fait
        d'ajouter la condition aver le nom “Task Done”
            lorsque la tâche avec le nom "Display Greeting" est fait 
    fin

**Listing 2.  Atomic Framework version of "Hello World!" in French**

Note that this descriptive language is identical to the Atomic XML version, which is compatible to the BPMN XML specification.  A team of people can now collaborate in a spoken language or in a graphical format together to develop Atomic processes. 