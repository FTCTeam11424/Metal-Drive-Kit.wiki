# The Messaging Framework

The Messaging Framework is one of Metal's interfaces designed to make interaction simpler and provides extra features which are particularly useful during development phases. The messaging framework essentially allows external processes using Metal to send instructions in the form of strings to Metal to then be interpreted as instructions which Metal then actuates in the robot or proper software components. The Messaging Framework may be extended during operation to add more features or re-map strings to different instructions.

The Messaging Framework exists largely to support control swapping, which essentially allows whoever is driving the robot to "swap" the functionality of a button or action on a controller with that of another. This functionality will always exist when the Messaging Framework is initialized, and requires that it be initialized to exist.

## Initialization

The Messaging Framework is initialized using the Metal function `setMaps();`. Upon calling, the Messaging Framework will be available throughout the remainder of the program's execution. Calling this function twice will result in the calling table being reset, meaning all strings will be reassigned to their default functions.

Initialization may also be carried out for just a single control set, if desired. This can be accomplished using either `setMapCtlr1();` or `setMapCtlr2();`. The difference between the two is significant: Control set 1 is for basic movements such as forwards, backwards, and turning. Control set 2 is for game-specific operations, such as picking up a block or identifying a pictogram. The easiest way to know the difference between the two is to determine which physical controller the function is mapped to; controller 1 or controller 2.

## Basic Operation

The Messaging Framework follows a very simple method of operation. The most important and most common function is the `sendMessage(String);` function. This takes a string as an argument, and does not return anything. The supplied string should be in the calling table, or the call will fail and raise an error. If you need to process a string at a point of execution at which the Messaging Framework may not have been initialized or which may not be in the calling table, you may use the `safeSendMessage(String);` function. This will not raise any errors, even if the Messaging Framework has not been initialized.