# UCI protocol: adding listeners for specific events / commands

This give demonstrate code usage to handle commands sent by the GUI or connected unit.
Assumptions:
 * You create references of the first uci::Listener instance, and not copies.
 * This uci::Listener instance exist as a class member.

#  Simple example
Quitting the program.


```
#!c++
// Write a lambda function that should be called.
auto listener = [&](std::map<std::string, std::string> arguments) {
  // Here you write some code that will quit the engine. Turning it off...
  engine.quit(); // this comes into the scope as a reference, [&]
};

// add this lambda function to a UCI event like "quit"
uciListener.addListener(uci::event::QUIT, listener);
```