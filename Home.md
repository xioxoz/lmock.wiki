# First steps to Lmock

## Summary

In this tutorial, we assume that you are already familiar with mocking techniques. If not, you can get many interesting information by reading:

* [The wikipedia page describing mocks](http://en.wikipedia.org/wiki/Mock_object)
* [Martin Fowler's article about mocks](http://martinfowler.com/articles/mocksArentStubs.html)

Since Lmock gets its inspiration from the most popular mocking frameworks, you may also be interested in looking at [Jmock](http://www.jmock.org), [EasyMock](http://easymock.org/) and [Mockito](http://code.google.com/p/mockito/).

*Note:* In this tutorial, the examples are written with JUnit4. Lmock is fully compatible with Android, thus JUnit3 too.

## The basics

Lmock relies on the following paradigm to design your tests: “a test tells a **story** that must comply with a **scenario** defined as a series of **expectations** using mocks”.

In other words, a test requires:
* Mocks for the different interfaces you need to fake
* A scenario, by creating expectations
* The test contents, representing the story
If ever the story is incoherent with the scenario, Lmock raises an exception at runtime.

The mocks are created by the Mock factory, as illustrated below:
```java
import com.vmware.lmock.impl.Mock; 

public class SimpleMockExample {
    @SuppressWarnings("unchecked")
    private final List<String> stringList = Mock.getObject(List.class);
    ...
}
```

This example creates a mock called `stringList`, faking an object implementing the standard Java interface `List`.

Remember that mocks always apply on interfaces, not classes. If you try to mock a class, you'll end up with a runtime exception!

The next example shows a trivial case implying scenarios and stories:
```java
import com.vmware.lmock.impl.Mock;
import com.vmware.lmock.impl.Scenario;
import com.vmware.lmock.impl.Story;
import static com.vmware.lmock.checker.Occurrences.*;

public class SimpleMockExample {
    @SuppressWarnings("unchecked")
    private final List<String> stringList = Mock.getObject(List.class);

    Scenario scenario = new Scenario() {
        {
            expect(stringList).get(0);
            willReturn(null).occurs(exactly(1));
            expect(stringList).add("hello");
            occurs(exactly(1));
        }
    };

    @Test
    public void testWillPass() {
        Story story = Story.create(scenario);
        story.begin();
        if (stringList.get(0) == null) {
            stringList.add("hello");
        }
        story.end();
    }

    @Test
    public void testWillFail() {
        Story story = Story.create(scenario);
        story.begin();
        stringList.add("hello");
        story.end();
    }
}
```
The class defines a `Scenario` that will be shared by several tests:
* At first, we expect the user tries to get the very first element of the list: `expect(stringList).get(0)`,
  * as a result, he will get a `null` element: `willReturn(null)`,
  * this operation must occur exactly 1 time: `occurs(exactly(1))`.
* Then, we expect the user to add a string into the list, the operation must occur exactly one time.

The first test `testWillPass()` runs a story complying with the scenario.
The story is:
* created and associated to the scenario, using the factory method `Story.create()`
* surrounded by a start point: `story.begin()`, and an end point: `story.end()`.

