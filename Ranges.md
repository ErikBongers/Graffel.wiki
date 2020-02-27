# Definition
Progress in time and numeric values can be expressed in ranges.
A range defines a continuous (as opposed to discrete) progression of time or numbers.
```
myrange = 1..10; // one to ten, including both one and ten.
```
When traversing a range, an interval must be given, allowing the discrete traversal.
```
for i in myrange/0.1 do_something_every_tenth();
```
Ranges can contain sub-ranges or slices.
```
//different notations of the same complex range.
oneToHundred = 1..100; //the simplest case.
oneToHundred = 1..10..100;
oneToHundred = (1..10)..100;
oneToHundred = 1..(10..100);
```
A slice has a start and end point and one of these can be left undefined, but not both.
```
toInfinity = 1..;
continueTill = ..999;
notAllowed = ..; //error
```
Note that the above statements all define ranges with one slice. A slice is just a helpful concept for explaining the building blocks of ranges. By itself, a slice cannot be created in graffel.

## Loops
A slice can be a loop
```
myLoop = (1..10)*5; // five times 1..10
not_a_loop = 1..10*5; // this is 1..50 !