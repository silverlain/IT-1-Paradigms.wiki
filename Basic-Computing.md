# [August 2016] State
A technical term for all the stored information, at a given point in time, to which a digital logic circuit or program has access. The output of a digital circuit or computer program at any time is completely determined by its current inputs and its state. More specifically, for a computer program which stores its data in variables represented as storage locations in the computer's memory, the contents of these memory locations at any given point in the program's execution is called the program's state.

# [August 2016] Runtime Environment
Refers to a set of core technologies that actually executes the code for an application. A virtual machine that runs on top of an actual machine and provides machine abstraction to allow programs to run is a form of runtime environment. Java JVM, Adobe Integrated Runtime (AIR), and .NET CLR are runtime environment examples that employ a specific byte code that runs on top of the OS and allows code to be portable without recompilation.

# [August 2016] Stateless System
A system where at any point in time the value of the outputs depends only on the values of the inputs after a certain processing time. A stateless system, if properly implemented, can be executed by multiple threads/tasks at the same time without any concurrency issues.

# [August 2016] Stateful System
A system where at any point in time the value of the outputs depends on the values of the inputs as well as that of an internal state, such that it behaves like a state machine with memory. That is, the same set of inputs can generate different outputs depending on previous inputs received by the system. A stateful system will require that multiple threads of execution access and update the internal state of the system in an exclusive way, hence there is a need for a serialization/synchronization point.

# [August 2016] Stateless Protocol
A communications protocol that treats each transaction as an independent request that is unrelated to any previous request so that communications consists of independent pairs of request and response. A stateless protocol does not require the server to retain session information or status about each communications partner for the duration of multiple requests. Examples include Internet Protocol (IP) and HTTP.

# [August 2016] Stateful Protocol
In contrast to stateless protocols, requires keeping of the internal state of the server. FTP and Telnet/TCP are examples of stateful protocols. For example, Telnet is a stateful protocol as the client connects to a server, issues commands, then disconnects from the server. The server must maintain state to be able to associate the requests together and understand they come from the same client.