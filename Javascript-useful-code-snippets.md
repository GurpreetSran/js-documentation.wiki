## Object Creation 

```
var newObj = {};
var newObj = Object.create(Object.prototype);
var newObj = Object();
```

#Basic Constructors

```
function Car( model, year, miles ) {
	this.model = model;
	this.year = year;
	this.miles = miles;
	
	this.toString = function () {
		return this.model + " has done " + this.miles + " miles";
	};
}

// Usage:
// We can create new instances of the car
var civic = new Car( "Honda Civic", 2009, 20000 );
console.log(civic.toString());
```


The above is a simple version of the constructor pattern but it does suffer from some
problems. Functions such as toString() are redefined for each of the new objects created using the Car
constructor. This isn't very optimal as the function should ideally be shared between all
of the instances of the Car type. It's trivial to work around this limitation as shown in below example:

```
function Car( model, year, miles ) {
	this.model = model;
	this.year = year;
	this.miles = miles;
}

Car.prototype.toString = function () {
	return this.model + " has done " + this.miles + " miles";
};
// Usage:
var civic = new Car( "Honda Civic", 2009, 20000 );
console.log( civic.toString() );

```

## Module Pattern

```
var testModule = (function () {
	var counter = 0; //Private variable

	//Everything in return will be public
	return {
		
		incrementCounter: function () {
			return counter++;
		},
		resetCounter: function () {
			counter = 0;
		}
	};
})();


// Usage:
testModule.incrementCounter();
testModule.resetCounter();

```

###Import mixins

This variation of the pattern demonstrates how globals (e.g jQuery, Underscore) can be
passed in as arguments to our module's anonymous function

```
// Global module
var myModule = (function ( jQ, _ ) {
	
	// No JQ and undersoce is available to use inside this module

// Pull in jQuery and Underscore
})( jQuery, _ );

```

### Exports

```
var myModule = (function () {
	// Module object
	var module = {},
	privateVariable = "Hello World";
	
	function privateMethod() {
		// ...
	}
	
	module.publicProperty = "Foobar";
	
	module.publicMethod = function () {
		console.log( privateVariable );
	};
	
	return module;
})();
```

### Module Pattern Advantages 

1. Cleaner to write and easier to understand from OO's perspective
2. Suppoerts private data

### Module Pattern Disadvantages 

1. When we wish to change visibility, we actually have to make changes to each place the member was used
2. inability to create automated unit tests for private members.


##The Revealing Module Pattern

```
var myRevealingModule = (function () {
	var privateCounter = 0;
	
	function privateFunction() {
		privateCounter++;
	}
	
	function publicFunction() {
		publicIncrement();
	}
	
	function publicIncrement() {
		privateFunction();
	}
	function publicGetCount(){
		return privateCounter;
	}

// Reveal public pointers to
// private functions and properties
	return {
		start: publicFunction,
		increment: publicIncrement,
		count: publicGetCount
	};
})();

//Usage
myRevealingModule.start(); 

```
### Advantages
1. This pattern allows the syntax of our scripts to be more consistent.
2. It also makes it more clear at the end of the module which of our functions and variables may be accessed publicly which eases readability.


### disdvantages







###Singletons



```
var mySingleton = (function() {
	var instance;

	function init() {
		function privateMethod() {
			console.log("I am private");
		}
		var privateVariable = "Im also private";
		var privateRandomNumber = Math.random();
		return {
			publicMethod: function() {
				console.log("The public can see me!");
			},
			publicProperty: "I am also public",
			getRandomNumber: function() {
				return privateRandomNumber;
			}
		};
	};

	return {
		getInstance: function() {
			if (!instance) {
				instance = init();
			}
			return instance;
		}
	};
})();

//http://stackoverflow.com/questions/31222765/javascript-singleton-pattern
```
### Observer and Pub Sub pattern --??? Find examples 

### Prototype Pattern and inheritance


#### Classical prototypal inheritance 

```
function Person(name) {
    this.name = name;
    this.type = 'Person';
}

Person.prototype.property = 'Prototype property';

function Student(id, name) {
    Person.call(this, name);
    this.type = 'Student';
    this.id = id;
}

function Dummy () {};
Dummy.prototype = Person.prototype;
Student.prototype = new Dummy();
Student.prototype.constructor = Student;

var james = new Student('45', 'James');
var garima = new Person('Garima');

console.log(james);
console.log(garima);
```

#### Prototypal inheritance using Object.create (ES5) 

```

function Person(name) {
    this.name = name;
    this.type = 'Person';
}

function Student(id, name) {
    Person.call(this, name);
    this.type = 'Student';
    this.id = id;
}

Student.prototype = Object.create(Person.prototype);
Student.prototype.constructor = Student;

var james = new Student('45', 'James');
var garima = new Person('Garima');

console.log(james);
console.log(garima);

```
#Command pattern

```
var person = {
    sayName: function (name) {
        return "My name is " + name;
    },
    sayAge: function (age) {
        return "My age is " + age;
    },
    sayGender: function (gender) {
        return "My gender is " + gender;
    }
}
person.execute = function (name) {
    return person[name] && person[name].apply(person, [].slice.call(arguments, 1));
}
console.log(person.execute("sayName", "Sethen"));
```
### The factory pattern


```
function Car(options) {
	this.doors = options.doors || 4;
	this.state = options.state || "brand new";
	this.color = options.color || "silver";
}


function Truck(options) {
	this.state = options.state || "used";
	this.wheelSize = options.wheelSize || "large";
	this.color = options.color || "blue";
}


function VehicleFactory() {}

VehicleFactory.prototype.vehicleClass = Car; //Set default to car

VehicleFactory.prototype.createVehicle = function(options) {
	switch (options.vehicleType) {
		case "car":
			this.vehicleClass = Car;
			break;
		case "truck":
			this.vehicleClass = Truck;
			break;
	}
	return new this.vehicleClass(options);
};

var carFactory = new VehicleFactory();

var car = carFactory.createVehicle({
	vehicleType: "car",
	color: "yellow",
	doors: 6
});

// Test to confirm our car was created using the vehicleClass/prototype Car
console.log(car instanceof Car); //true
// Outputs: Car object of color "yellow", doors: 6 in a "brand new" state
console.log(car);
```

####Approach #1: Modify a VehicleFactory instance to use the Truck class

```
/*
var movingTruck = carFactory.createVehicle({
	vehicleType: "truck",
	state: "like new",
	color: "red",
	wheelSize: "small"
});

// Test to confirm our truck was created with the vehicleClass/prototype Truck
// Outputs: true
console.log( movingTruck instanceof Truck );
// Outputs: Truck object of color "red", a "like new" state
// and a "small" wheelSize
console.log( movingTruck ); */
```
####Approach #2: Subclass VehicleFactory to create a factory class that builds Trucks

```
function TruckFactory() {}
TruckFactory.prototype = new VehicleFactory();
TruckFactory.prototype.vehicleClass = Truck;
var truckFactory = new TruckFactory();
var myBigTruck = truckFactory.createVehicle({
	state: "omg..so bad.",
	color: "pink",
	wheelSize: "so big"
});

console.log(myBigTruck instanceof Truck);
// Outputs: Truck object with the color "pink", wheelSize "so big"
// and state "omg. so bad"
console.log(myBigTruck);
```

####When To Use The Factory Pattern
1. When our object or component setup involves a high level of complexity
2. When we need to easily generate different instances of objects depending on the environment we are in
3. When we're working with many small objects or components that share the same properties
4. When composing objects with instances of other objects that need only satisfy an API contract (aka, duck typing) to work. This is useful for decoupling.


####When Not To Use The Factory Pattern
1. Unless providing an interface for object
creation is a design goal for the library or framework we are writing.
2. Due to the fact that the process of object creation is effectively abstracted behind an
interface, this can also introduce problems with unit testing depending on just how
complex this process might be.


####Abstract Factories ????

### Mixins (Using _ extend)
```
var myMixins = {
	moveUp: function() {
		console.log("move up");
	},
	6 / 1 / 2015 Learning JavaScript Design Patterns
	http: //addyosmani.com/resources/essentialjsdesignpatterns/book/ 83/129
		moveDown: function() {
		console.log("move down");
	},
	stop: function() {
		console.log("stop! in the name of love!");
	}
};
We can then easily extend the prototype of existing constructor functions to include this
behavior using a helper such as the Underscore.js _.extend() method:
	// A skeleton carAnimator constructor
	function CarAnimator() {
		this.moveLeft = function() {
			console.log("move left");
		};
	}
	// A skeleton personAnimator constructor
function PersonAnimator() {
	this.moveRandomly = function() { /*..*/ };
}
// Extend both constructors with our Mixin
_.extend(CarAnimator.prototype, myMixins);
_.extend(PersonAnimator.prototype, myMixins);
// Create a new instance of carAnimator
var myAnimator = new CarAnimator();
myAnimator.moveLeft();
myAnimator.moveDown();
myAnimator.stop();
// Outputs:
// move left
// move down
// stop! in the name of love!
```

###The Decorator Pattern
```
// The constructor to decorate
function MacBook() {
	this.cost = function() {
		return 997;
	};
	this.screenSize = function() {
		return 11.6;
	};
}
// Decorator 1
function memory(macbook) {
	var v = macbook.cost();
	macbook.cost = function() {
		return v + 75;
	};
}
// Decorator 2
function engraving(macbook) {
	var v = macbook.cost();
	macbook.cost = function() {
		return v + 200;
	};
}
// Decorator 3
function insurance(macbook) {
	var v = macbook.cost();
	macbook.cost = function() {
		return v + 250;
	};
}
var mb = new MacBook();
memory(mb);
engraving(mb);
insurance(mb);
console.log('Cost: ',mb.cost());
console.log('Screen Size: ', mb.screenSize());

```

### Pub Sub pattern
```
```

### Flyweight pattern
```
```

### MVC
```
Why nagular is called MV* - It has controllers???
```


### Currying
```
```