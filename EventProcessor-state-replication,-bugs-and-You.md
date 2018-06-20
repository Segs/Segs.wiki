This page should evolve into full documentation of the SEGS EventProcessor support for game component testing/regression avoidance/performance optimization

The idea itself is based on [deterministic reactors](http://ithare.com/production-crashes-post-factum-debugging-logging-replayable-deterministic-reactors/) 

So, a hand-wavy example of usage in testing/regression in our cmake files:
```cmake
# this file contains all regression test invocations
add_test(NAME regression_login_crash_I547 
         COMMAND component_runner ${test_cases}/login_crash_I547.bin
)
```
where `component_runner` is an executable that can load a serialized state of an EventProcessor + a number of Events that the isolated component will 'receive' on it's input queue.

To get to this point we will have to:
- [ ] Have a very fast EventProcessor state serialization.
- [ ] Isolate the EventProcessor state, all state accessed by an EventProcessor is 'owned' by it, thus we will not have to worry about non-deterministic changes in EventProcessor relevant state.
- [ ] Creating an instance of event processor in 'fake' environment must be possible ( access to all other EventProcessor/OS interfaces will have to be abstracted )
- [ ] In addition to the currently available over-the-wire  methods of serializing some of the SEGSEvents, we will need a quick&dirty in-memory serialization of **ALL** SEGSEvents to store a number of them in EventProcessor's 'debug' area.
- [ ] Register all EventProcessor 'instances' in the global array accessible by a crash handler
- [ ] Write the 'debug' state of all EventProcessors on application crash.

In case we have a working high-level-crash-dumps and too much time on our hands we might consider adding a bug reporting functionality, that will
1. Provide a web-page that will allow uploading of compressed app-crash files
2. Will automatically run `component_runner` on provided crash file to identify the component that crashed by iterating over components in app-crash and trimming the provided file to only contain 'debug' data from crashing components.
3. Will automatically try running versions of `component_runner` from other branches, to check if the reported bug was fixed ( in case of bug-report from older version ), or is a regression.
4. After logging in with github credentials will automatically create a proper Issue with link to reduced app-crash.

