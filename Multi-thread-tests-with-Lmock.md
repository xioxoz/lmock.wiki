# Summary
Lmock provides a support to validate applications implying multiple threads.
Such threads can:
* Either be created by the tests
* Or be spawned by objects indirectly invoked by the tests
In both cases, Lmock introduces a number of concepts and methods that simplify the tracking of those threads and allow to inject mocked invocations.

Like the “traditional” mocking framework offered by Lmock, you can use either some “classical” programming paradigms to design multi-threaded tests or rely on a more friendly form, using masquerades.

# Main concepts

The multi-thread support in Lmock is pretty rich, thus a little bit more complex to put in place than simple – mono-threaded – tests. It introduces a number of ideas presented here-in.

## Testing thread vs. threads under test

The first main idea is that a test always include a testing thread and some threads under test.
The testing thread is typically the one launched by your testing framework, running the test method.

Typically, this thread (and no other thread than this one) will:
* create the mock objects,
* define the scenario and the stubs
* begin and end the test

The threads under test are the threads that actually implement the tested objects. They may:
* be the testing thread itself
* be created by the testing thread
* be indirectly created by the testing thread or other threads under test, as a consequence of the test execution

## Actors

The basic principle of Lmock is to identify the threads under test on the fly: whenever a thread invokes a mock, Lmock checks if it knows it. If not, it tries to associate it to a scenario and a set of stubs (defined by the testing thread). Such a set is denoted as an “actor of the test”.
Quite obviously, if a thread under test never invokes any mock object, it cannot be fetched, thus does not contribute to the test from Lmock standpoint.

The association of a thread with its corresponding actor is helped by specific thread checkers defined by the user. Lmock comes with a number of default checkers, defined by `com.vmware.lmock.checker.ThreadChecker`:
* `equalTo(thread)`: the thread is explicitly specified by the user
* `threadsCalled(name)`: the corresponding thread should have the specified name.
* `instancesOf(class)`: the class of the corresponding thread is given by class.
* `anyThread`: any thread will match
Of course, you may also define your own checker if ever none of the above helper suits your expectations.

The definition of an actor is achieved by specific methods given by `com.vmware.lmock.mt.Actor`:
* `anActorForThread(thread)`: explicitly tell the thread to associate to the actor under construction
* `anActorForThreadLike(checker)`: the actor will be associated to the very first thread that:
  * Invokes the method of a mock
  * Whose profile matches the specified checker
Also, Lmock defines `anActorForCurrentThread()`, which is expected to represent the testing thread.
In fact, this actor is managed by default by Lmock and should not be explicitly used in the tests.

## Scenarios and tests

Once you have defined the actors contributing to the test, you must associate them to scenarios and stubs.
Lmock is quite flexible for this, in the sense that:
* Several actors may share the same scenario, or (non exclusive) use different scenarios (which are considered as being played in parallel)
* Several actors may rely on the same set of stubs, or use their own stubs
Any combination is possible, in fact... The multi-thread support in Lmock was thought with different use-cases in mind:
* Your threads are independent from each other, but you know what each of them exactly does: each thread/actor has its own scenario
* Your threads are inter-dependent... The result is that their execution leads to a predictable sequence of invocations: create a single scenario associated to every thread/actor

In both cases, the actors may use a common set of stubs or rely on their own set if they have some very specific behaviors.
With the “classical” framework you can easily express such associations thanks to two methods:
* `actor.following(scenario)`: your actor is associated to the given scenario
* `actor.using(stubs)`: your actor relies on the given stubs to operate
Creating a story with multiple actors
When the scenarios, stubs and actors are properly created, the testing thread can start the story, using Story.create. The only difference with the basic Story.create method is that the method receives the list of actors implied in the story instead of the scenario/stubs.

The following example gives an illustration of a typical sequence to create a test implying multiple threads. More specifically, this test defines:
* One scenario (`scenario12`), to which two actors (`actor1` and `actor2`) contribute
* One set of stubs (`stubs23`), referenced by two actors (`actor2` and `actor3`)