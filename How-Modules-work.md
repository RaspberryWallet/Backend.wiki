First `register()` is run during module initialization (on request from the Manager).
It should contain all the resets needed for it to work. **It's not the constructor!**

Then `check()` is being called periodically until `true` by Module.java (Manager starts the Module).
**TODO: Module.java** create timeout



