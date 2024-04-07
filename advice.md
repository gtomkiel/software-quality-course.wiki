# Advice for used design patterns

## 1. Factory pattern
In case of this project factory pattern can be implemented to create ```SlideItem``` objects.

It provides an interface for creating objects in a superclass, but allows subclasses to change the object type.

Benefits of this approach are:
   - Abstraction of Object Creation
   - Code Reusability
   - Flexibility 


## 2. Observer pattern
The ```Presentation``` class is maintaining the state of the presentation and the ```SlideViewerComponent``` class is displaying the state. Observer pattern could be used here.

```Presentation``` would be the Subject and ```SlideViewerComponent``` would be the Observer. Whenever the state of the Presentation changes, all its observers are notified.  

Benefits of this approach are:
   - Dynamic Relationships
   - Broadcast Communication
   - Abstraction of Complex Update Logic