Components

         Describables
         Parser
         IOInteraface
Describables

                The describables system provides a list of describable items to the parser to use in a spe. Describables are not limited to actual game items in a room, but any aspect of the room that can be described or acted upon, this includes;

         NPCs
         Players
         Game Objects
         Containers
         Effects
         Items
         Intractable Elements (chairs, equipment, other features of the room)
         Exits
         The Room itself
Describable Element

                A describable element breaks a single description down into a base element type, its name, and a series of adjectives that can be used to describe it. Elements can be flagged as containers that will have other nested element in it. Elements can contain specific descriptions that can be used or descriptions can be automatically created from the element type and adjectives.

Describable Context

The core game engine is responsible for providing all the describable elements to the parser system in the form of a DesribableContext. This context contains a nested tree of DescribableElementInstance objects. Each instance references a specific Element definition as well as a location and a quantity. The location is relative to its the parent container, allowing for deeper inspection of containers such as chests as needed. The entire Context is passed to the parser to be used as a source for argument matching on verb actions.

Since an entire room can be converted into a describable context, the parser is able to work at an abstracted level from the backend game system.

Viewer Context

                A viewer context is a special variant of a describable context in that it is all the elements that can be described about the viewer of a Describable Context. This includes all items and equipment held by the player in inventory. It exists to allow verb actions in the parser to transfer elements to and from the environment context and the player.

Parser

                The parser is built on a basic word system that breaks each line into a series of words and picks out the verb based actions from the stream and builds up a list of arguments that are then realized against the current description context. The parser is aware of ‘filler words” such as ‘the’, ‘a’, ‘an’ and the like and will ignore them as arguments to allow for more natural input.

Verb

                The parser has a series of verb actions registered that it can use to apply actions based on text input. Each verb contains a series of words that can be used to trigger it as well as a list of expected arguments. Each verb is a derived class implemented as managed code in the core system, a compiled dll, or using a scripting system. These derived classes provide an action function that is called when the parser gathers the correct terms and arguments.

Arguments

Arguments are defined using a series of type specifies that include items such as;

         Noun
         Item Name
         Direction
The parser uses a Verbs argument specification to locate the words in the command stream after the verb word that matches the action. The parser will use the description context to match words in the command stream with the desired argument type, such as looking for item names or adjectives for verbs that want an item name or a noun. The realized argument list is then passed to a verb instance for action

Verb Instance

                A verb instance is created after the parser has processed a command stream and found all the arguments for a specific verb. Words in the command stream that do not match directly with described elements are attached to the argument as adjectives. The verb action function is given the verb instance as well as the Describable and Viewer Contexts when it is called and can manipulate them in any way it needs. This includes getting and putting items and moving the player from one room to another.

IO Interface

                The parser does not contain its own input or output code, but relies on generic interface objects. This allows the parser to be hooked into a variety of different systems that interact directly with a console, a telnet network connection, or scripts for testing.