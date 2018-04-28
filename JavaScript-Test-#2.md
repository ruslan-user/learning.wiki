_Part #1_ <br>
In this test you will be creating a robot called "Spike". The robot will be able to walk and talk. <br>
1. Create an empty object called `robot`.
2. Assign property `name` with value `Spike` to the object.
3. Create a function `sayHello` that logs to the console - "Hello, I'm Spike"
4. Create a function `startWalking` that logs to the console - "I'm starting to walk"
5. Create a function `stopWalking` that logs to the console - "I'm stopping"
6. Assign all the functions to the object
7. Call all the object functions to check if they work correctly

_Part #2_ <br>
We want to know what Spike is doing. When we call `startWalking` the robot must tell us that he is walking. And same with `stopWalking`, the robot must tell us that he is standing. <br>
1. Create a variable `robotIsWalking` (this variable will store a boolean value)
2. In `startWalking` function body add `true` value to the `robotIsWalking` variable
3. In `stopWalking` function body add `false` value to the `robotIsWalking` variable
4. Create and assign to the robot object a function called `report`. Inside this function body log to the console a "I'm walking" or "I'm standing" string. (use `if` condition and our `robotIsWalking` variable to check it)
5. Call all the functions to check if they work correctly.