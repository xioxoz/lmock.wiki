# Summary

In this tutorial, we assume that you are already familiar with mocking techniques. If not, you can get many interesting information by reading:

* [The wikipedia page describing mocks](http://en.wikipedia.org/wiki/Mock_object)
* [Martin Fowler's article about mocks](http://martinfowler.com/articles/mocksArentStubs.html)

Since Lmock gets its inspiration from the most popular mocking frameworks, you may also be interested in looking at [Jmock](http://www.jmock.org), [EasyMock](http://easymock.org/) and [Mockito](http://code.google.com/p/mockito/).

*Note:* In this tutorial, the examples are written with JUnit4. Lmock is fully compatible with Android, thus JUnit3 too.

# The basics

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

Naturally, stories may begin but never end, for example because an exception occurs or an assertion fails. In fact, the goal of the end method is to verify that when the story finishes, the scenario is actually completed (this is the equivalent of `assertIsSatisfied` in Jmock).

The second test (`testWillFail`) fails, because the user does not call `stringList.get(0)`, while it was expected to occur exactly 1 time. As a result, a runtime exception is raised, providing information about the progress of Lmock regarding the scenario:

```
com.vmware.lmock.exception.UnsatisfiedOccurrenceError: expectation error:
expectation 'interface java.util.List.get(Integer=0):returns(null)/[1..1]' was not fully satisfied what happened up to now:
satisfied 0 times: interface java.util.List.get(Integer=0):returns(null)/[1..1]
...
```

*Note:* you may feel a bit uncomfortable with the above syntax, requesting to explicitly create a scenario and assign a story... In fact, Lmock provides a much concise way to define your scenarios and stories, by creating masquerades. Patience, we'll soon explain how to create your masquerades.

# Stories behind the scenes

To properly design your tests you may think of scenarios as checklists of expectations and a story as a *pointer* progressing through this checklist. Whenever your test is invoking the method of a mock, Lmock checks if this *invocation satisfies the pointed expectation*. If not, an exception is raised, otherwise, a specific result is returned and the pointer progresses.

Let's consider, for example, the scenario:
|     | Invocation | Must happen... | Result |
| --- | --- | --- | --- |
|  1  | `stringList.get(0);` | Exactly 1 time | `null` |
|  2  | `stringList.add("hello");` | Exactly 1 time | Not applicable (`void`) |
|  3  | `stringList.get(0);`| Exactly 1 time | `"hello"` |

The corresponding code is:
```java
Story story = Story.create(new Scenario() {
    {
        expect(stringList).get(0);
        occurs(1);
        willReturn(null);
        expect(stringList).add("hello");
        occurs(1);
        expect(stringList).get(0);
        willReturn("hello");
        occurs(1);
    }
});
```

Let's run the following test:
```java
story.begin();
if (stringList.get(0) == null) {
    stringList.add("hello");
    assertEquals("hello", stringList.get(0));
}
story.end();
```

On second line, the test satisfies the first expectation of the checklist. Since the invocation must happen exactly one time, the pointer is moved to the second expectation of the checklist.

One third line, the test satisfies the second expectation of the checklist. Since the invocation must happen exactly one time, the pointer is moved to the third expectation of the checklist.

On line 4, the test satisfies the third expectation of the checklist. Since the invocation must happen exactly one time, the pointer is moved to the end of the checklist. No additional invocation should happen now.

Now, let's run the test:
```java
story.begin();
if (stringList.get(0) == null) {
    stringList.add("hello world");
    assertEquals("hello", stringList.get(0));
} else {
    fail("was not expecting data in the list...");
}
story.end();
```

On line 2, the test satisfies the first expectation of the checklist. Since the invocation must happen exactly one time, the pointer is moved to the second expectation of the checklist.

One line 3, the test performs an invocation that doesn't match the expectation currently pointed at (the argument should be `"hello"`, not `"hello world"`). Lmock considers that it cannot move the pointer, since the expected invocation must happen exactly one time.

As a consequence, it throws an exception:

```
com.vmware.lmock.exception.UnsatisfiedOccurrenceError: expectation error: expectation 'interface java.util.List.add(String=hello):void/[1..1]' was not fully satisfied
what happened up to now:
satisfied 1 times: interface java.util.List.get(Integer=0):returns(null)/[1..1] satisfied 0 times: interface java.util.List.add(String=hello):void/[1..1]
...
```

You may notice that the exception comes with a summary of the checklist (“what happened up to now”). This is called the story track. You may read that story track at any moment by calling the static method `StoryTrack.get()`.

# Clauses

In the Lmock terminology, a **clause** represents any method contributing to the specification of an expectation (or a **stub**, as explained later in this tutorial).

Up to now, you have discovered a certain number of such clauses:
* `expect`: creates a new expectation on a given mock
* `occurs`: specifies how an expectation must occur to let the pointer progress
* `willReturn`: defines the value returned by the mocked invocation

More formally, Lmock defines clauses to
* Manage expectations
* Define the prototypes of the expected methods
* Specify how expectations must occur
* Specify the results of invocations.

Except for the second case, all the clauses return the expectation under construction and so can be included in cascaded invocations.

In other words, you can indifferently write:

```java
expect(stringList).get(0);
occurs(1);
willReturn(null);
```

Or:

```java
expect(stringList).get(0);
expect().occurs(1).willReturn(null);
```

Or even:

```java
expect(stringList).get(0);
occurs(1).willReturn(null);
```

That's only a matter of taste...

# Managing expectations with clauses

The expect clause comes in two forms:
* To create a new expectation for a given mock, use `expect(mock)` and append the invoked method,
* To remind the expectation under construction, use expect(), like in
`expect().occurs(1)`.

# Defining prototypes of invocations with clauses

In all our previous examples, the invoked methods were expressed with specific argument values. This is somehow too restrictive.

For that reason, Lmock defines the argument clauses (sometimes called with clauses), which allow to define more generic types of arguments:
* `with(value)` specifies that value is expected as argument
* `anyOf(type)` specifies that any object of type (or an inheriting class) is expected
* `aNonNullOf(type)` is the same as `anyOf(type)`, except that the argument must not be null
• `with(checker)` allows to defer the checking of arguments to specific mechanism, called `Checker`, described later in this wiki.

It is very important to remember that **you cannot mix argument clauses with specific argument values**.

For example, the expression
```java
expect(stringList).add(1, anyOf(String.class));
```
Is wrong... It must be specified as:
```java
expect(stringList).add(with(1), anyOf(String.class));
```