1. Observations between asyncio and threading behavior. See video: [Asyncio Behaviors](https://drive.google.com/file/d/1BPI8rN8xiKv7siBjPO787EntgWrl-oJr/view?usp=drive_link).
    * Threading behavior is the asynchronous behavior that I want but there is too much overhead (roughly 80 seconds vs 1000 seconds).
    * This is the normal behavior in JavaScript when a function defined asynchronously is called synchronously. However, in Python, the function returns a coroutine and does not run.
1. Working with threads helped me fix this issue: Due to the way threads behave, they were sharing class variables that are supposed to be restricted to functions. The class variables were not reset and threw errors. The comparator module was refactored and classes were converted to functions.
1. Turns out I do not need to deal with threads. <code>asyncio.gather/asyncio.wait</code> are enough. But I observed weird behaviors:
    * **A)** If all code in <code>async</code> functions (that are provided to <code>asyncio.gather/asyncio.wait</code>) are synchronous and/or contain <code>await asyncio.sleep(0)</code>, they cause <code>asyncio.gather/asyncio.wait</code> to run <code>async</code> functions synchronously.
    <pre>
        async def test_1():
            # func is executed synchronously
            func()
        
        async def test_2():
            # func is executed synchronously
            await asyncio.sleep(0)
            func()
    </pre>
    * **B)** <code>await asyncio.sleep(0.1)</code> causes <code>asyncio.gather/asyncio.wait</code> to run <code>async</code> functions asynchronously.
    <pre>
        async def test_2():
            # func is executed asynchronously
            await asyncio.sleep(0.1)
            func()
    </pre>
    * **C)** For more info, see video: [Async/Sync Behaviors](https://drive.google.com/file/d/1d77uQaF9NA2C7tM17xQf292gZKl648iu/view?usp=drive_link). As an example, let's say we are testing 2 versions of an algorithm, one of which is faster and the other is slower. Each version is provided the same use cases.
        * If both versions are provided, <code>asyncio.gather/asyncio.wait</code> doesn't finish all use cases provided to the faster version. The unfinished use cases provided to the faster version surprisingly finish slower than use cases provided to the slower version.
        * On the other hand, if only the faster version is provided, all use cases finish fast as expected.