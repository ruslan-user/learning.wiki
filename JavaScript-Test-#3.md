In this test you have to create a car (object). The car object should have:
* A `name` (string), `engineIsWorking` (boolean) and `currentGear` (number) properties.
* Methods `startEngine`, `stopEngine`, `nextGear`, `prevGear` (functions). 
* `startEngine` and `stopEngine` set `engineIsWorking` property to `true` or `false`.
* `nextGear` and `prevGear` increment and decrement `currentGear` property by 1.

_Note: `currentGear` should not exceed the value of 3 and should not be less than 1._

When the test is done the following lines should work properly:
```javascript
car.startEngine()
console.log(car.engineIsWorking) // true

car.nextGear()
console.log(car.currentGear) // 2

car.nextGear()
console.log(car.currentGear) // 3

car.nextGear()
console.log(car.currentGear) // 3

car.prevGear()
console.log(car.currentGear) // 2

car.prevGear()
console.log(car.currentGear) // 1

car.prevGear()
console.log(car.currentGear) // 1

car.stopEngine()
console.log(car.engineIsWorking) // false
```