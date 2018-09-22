`encrypt(data)` is a function which takes data from the Manager (private key part) and returns encrypted information to be stored in the database.

First `register()` is run during module initialization (on request from the Manager).
It should contain all the resets needed for it to work. **It's not the constructor!**

Then `check()` is being called periodically until `true` by Module.java (Manager starts the Module).
**TODO: Module.java** merge timeout for Module.java

`process()` should always call `decrypt()` from parent class (Module) with an anonymous `Decrypter`. Data (encrypted key part from the database) will be automatically provided by Module/Manager class inside `decrypt` and stored in a variable.


To set encrypted data inside a Module, Manager uses `setPayload(byte[])`. To obtain a clear result of decryption, Manager will call `getResult()` which can throw `DecryptionException` when something goes wrong.


