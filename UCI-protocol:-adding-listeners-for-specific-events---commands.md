This give demonstrate code usage to handle commands sent by the GUI or connected unit.
Assumptions:
 * You create references of the first uci::Listener instance, and not copies.
 * This uci::Listener instance exist as a class member.

#  Simple example
Quitting the program.


```cpp

::uci::Listener uciListener;

// Write a lambda function that should be called.
auto listener = [&](::uci::arguments_t arguments) { // ::uci::arguments_t = std::map<std::string, std::string>
  // Here you write some code that will quit the engine. Turning it off...
  engine.quit(); // this comes into the scope as a reference, [&]
};

// add this lambda function to a UCI event like "quit"
uciListener.addListener(::uci::event::QUIT, listener);
```

Starting the listener thread. Remember to join the thread at the end of the main function (!).
```cpp

::uci::Listener uciListener;

uciListener.setupListener(); // Now listens for incoming UCI commands
```