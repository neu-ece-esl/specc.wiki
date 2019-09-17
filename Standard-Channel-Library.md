# SpecC Standard Channel Library

The SpecC standard channel library provides well-known mechanisms for synchronization, resource management and communication.            

The interfaces and channels listed in the following sections can be expected to be part of any SpecC language implementation. Furthermore, each of these interfaces and channels can be expected to be available for import into any design, by using the interface or channel name as argument to the import declaration.

Examples of standard channel usage are found in: ```$SPECC/examples/sync```

# SpecC [LRM](https://nuforge.coe.neu.edu/gf/download/wikifiles/24/571/SpecC_LRM_20_wBm.pdf) Appendix B2 describes the channel semantics as follows:

# Semaphore channel

Purpose: Protected access to shared resources

## Synopsis

~~~ Java
interface i semaphore {
  void release(void); void acquire(void); bool attempt(void);
};

channel c semaphore(in const unsigned long c) implements i semaphore;
~~~


## Semantics

(a) Each thread must call _acquire()_ before using a resource and call _release()_ when the resource is not used any more. Calling _release()_ without prior call to _acquire()_ is illegal.

(b) Calling _acquire()_ multiple times in order to reserve multiple resources at the same time is legal. However, a deadlock situation may occur if an insufficient number of resources is available.

(c) _release()_ may only be called as many times as _acquire()_ has been called.

(d) Calling _acquire()_ may suspend the calling thread indefinitely.

(e) Method _attempt()_ tries to aquire a resource without any waiting and returns imme­diately with or without success. _attempt()_ returns false if the resource could not be acquired, and true if the resource has successfully been acquired.

(f) A successful _attempt()_ must be followed by a call to _release()_. An unsuccessful _attempt()_ must not be followed by a call to _release()_.

(g) If a thread needs to obtain multiple resources at the same time, a global partial order of obtaining the resources should be used, otherwise deadlock situations may occur.

(h) One channel instance is required for each set of shared resources.

(i) The number of available resources is given as an external count which must be spec­ified at the time of the channel instantiation.

# Mutex channel

Purpose: Mutually exclusive access to a shared resource; binary semaphore

Synopsis

~~~ Java 
interface i semaphore { 
  void release(void); void acquire(void); bool attempt(void);
};

channel c mutex implements i semaphore;
~~~

## Semantics

(a) Each thread must call _acquire()_ before using a resource and call _release()_ when the resource is not used any more. Calling _release()_ without prior call to _acquire()_ is illegal.

(b) Calling _acquire()_ multiple times in order to reserve multiple resources at the same time is legal. However, a deadlock situation may occur if an insufficient number of resources is available.

(c) _release() _may only be called as many times as _acquire()_ has been called.

(d) Calling _acquire()_ may suspend the calling thread indefinitely.

(e) Method _attempt()_ tries to aquire a resource without any waiting and returns imme­diately with or without success. _attempt()_ returns false if the resource could not be acquired, and true if the resource has successfully been acquired.

(f) A successful _attempt()_ must be followed by a call to _release()_. An unsuccessful _attempt()_ must not be followed by a call to _release()_.

(g) If a thread needs to obtain multiple resources at the same time, a global partial order of obtaining the resources should be used, otherwise deadlock situations may occur.

(h) One channel instance is required for each mutex.

# Critical section channel

Purpose: Protected access to a critical section

## Synopsis

~~~ Java
interface i critical section {
 void enter(void); void leave(void); 
};

channel c critical section implements i critical section;
~~~

## Semantics

(a) Each thread must call _enter()_ before entering the critical section and call _leave()_ after leaving the critical section.

(b) Calling _leave()_ without prior call to _enter()_ is illegal.

(c) Calling _enter()_ twice without _leave()_ in between is illegal.

(d) Calling _leave()_ twice without _enter()_ in between is illegal.

(e) Calling _enter()_ may suspend the calling thread indefinitely.

(f) If a thread needs to enter multiple critical sections at the same time, a global partial order of entering the sections should be used, otherwise deadlock situations may occur.

(g) One channel instance is required for each critical section.

# Barrier channel

Purpose: Barrier synchronization, rendezvous

## Synopsis

~~~ Java
interface i barrier {
  void barrier(void); 
};
channel c barrier(in unsigned long N) implements i barrier;
~~~

## Semantics

(a) Each participating thread calls _barrier()_ to synchronize with the other participating threads at the barrier.

(b) A call to _barrier()_ will suspend the calling thread until all other participating threads have arrived at the barrier. Then, all participating treads resume their execution.

(c) Calling _barrier()_ may suspend the calling thread indefinitely.

(d) One channel instance is required for each barrier.

(e) At the time of barrier instantiation, the number _N_ of participating threads that use the barrier is fixed.

(f) Exactly _N_ threads must use the barrier. If less than _N_ or more than _N_ threads use the barrier, the behavior is undefined.

# Token channel

Purpose: Modeling Petri nets with consumers and producers

## Synopsis

~~~ Java
interface i consumer {
  void consume(unsigned long n); 
};

interface i producer {

void produce(unsigned long n); };

interface i token

{

void produce(unsigned long n); void consume(unsigned long n); };

channel c token implements i producer, i consumer, i token;
~~~

## Semantics

(a) _i consumer _represents a consumer interface to a token channel as known from Petri nets. Each connected thread acts as a consumer.

(b) _i producer _represents a producer interface to a token channel as known from Petri nets. Each connected thread acts as a producer.

(c) _i token _represents a general interface to a token channel as known from Petri nets. Each connected thread may act as both, a consumer and/or producer.

(d) A consumer calls _consume(n)_ to consume _n_ tokens.

(e) A call to _consume()_ will return immediately if the requested number of tokens is already present, consuming those tokens.

(f) A call to _consume()_ will block the caller if not enough tokens are present, until a sufficient number of tokens has been produced.

(g) Calling _consume()_ may suspend the calling thread indefinitely.

(h) A producer calls _produce(n)_ to produce _n_ tokens.

(i) A call to _produce()_ will produce the given number of tokens and immediately return.

(j) One token channel instance may be used multiple times and with multiple consumers and/or producers.

(k) If used for production and consumption by the same thread, the thread may consume its own tokens.

# Queue channel

Purpose: Type-less, fixed-size queue for use with any number of senders and receivers

## Synopsis

~~~ Java
interface i sender {
 void send(void *d, unsigned long l); 
};

interface i receiver{
 void receive(void *d, unsigned long l); 
};

interface i tranceiver{
 void send(void *d, unsigned long l); 
 void receive(void *d, unsigned long l);
};

channel c queue(in const unsigned long size) implements i sender, i receiver, i tranceiver;
~~~

### Parameters :

~~~ Java
void *d : Data pointer
unsigned long l : length of the data
~~~

## Semantics

(a) A thread connected to the interface _i sender_ acts as a sender.

(b) A thread connected to the interface _i receiver_ acts as a receiver.

(c) A thread connected to the interface _i tranceiver_ acts as a tranceiver. In other words, it may act as a sender, receiver, or both.

(d) A call to _send()_ sends out a packet of data to a connected channel.

(e) Calling _send()_ may suspend the calling thread indefinitely.

(f) A call to _receive()_ receives a packet of data from a connected channel.

(g) Calling _receive()_ may suspend the calling thread indefinitely.

(h) Data packets are typeless (represented by an array of bytes) and may vary in size for separate calls to _send()_ and _receive()_.

(i) The queue channel _i queue_ operates in first-in-first-out (FIFO) mode.

(j) One channel instance is required for each queue.

(k) Multiple threads may use the same channel instance.

(l) The size (number of bytes) of the queue must be specified at the time of the channel instantiation. The data packet size must not be larger than the specified size of the queue.

(m) If different packet sizes are used with the same queue, a receiver may receive only partial or multiple packets depending on the requested packet size.

(n) If insufficient space is available in the queue, _send()_ will suspend the calling thread until sufficient space becomes available.

(o) If insufficient data is available in the queue, _receive()_ will suspend the calling thread until sufficient data becomes available.

# <font size="6">Handshake channel</font>

Purpose: Safe one-way synchronization between a sender and a receiver

## <font size="5">Synopsis</font>

~~~ Java
interface i receive {
   void receive(void);
}; 

interface i send {
void send(void);
}; 

channel c handshake implements i send, i receive;

## Semantics

(a) A thread connected to the interface _i send_ acts as a sender.

(b) A thread connected to the interface _i receive_ acts as a receiver.

(c) A call to _receive()_ lets the receiver wait for a handshake from the sender.

(d) If a handshake is present at the time of _receive()_, the call to _receive()_ will immediately return.

(e) If no handshake is present at the time of _receive()_, the calling thread is suspended until the sender sends the handshake. Then, the receiver will resume its execution.

(f) Calling _receive()_ may suspend the calling thread indefinitely.

(g) A call to _send()_ sends a handshake to the receiver. If the receiver is waiting at the time of the _send()_, it will wake up and resume its execution. Otherwise, the handshake is stored until the receiver calls _receive()_.

(h) Calling _send()_ will not suspend the calling thread.

(i) The behavior is undefined if _send()_ is called successively without any calls to _re­ceive()_.

(j) Only one sender and one receiver may use the channel at any time. Otherwise, the behavior is undefined.

# <font size="6">Double handshake channel</font>

Purpose: 2-way handshake channel for type-less data transfer from a sender to a receiver

## Synopsis

~~~ Java
interface i sender {
 void send(void *d, unsigned long l);
}; 

interface i receiver {
  void receive(void *d, unsigned long l);
}; 
channel c double handshake implements i sender, i receiver;
~~~

### Parameters :

void *d : Data pointer

unsigned long l : length of the data

## <font size="5">Semantics</font>

(a) A thread connected to the interface _i sender_ acts as a sender.

(b) A thread connected to the interface _i receiver_ acts as a receiver.

(c) A call to _send()_ sends out a packet of data to a connected channel.

(d) Calling _send()_ may suspend the calling thread indefinitely.

(e) A call to _receive()_ receives a packet of data from a connected channel.

(f) Calling _receive()_ may suspend the calling thread indefinitely.

(g) Data packets are typeless (represented by an array of bytes) and may vary in size for separate calls to _send()_ and _receive()_.

(h) The channel _c double handshake_ operates in rendezvous fashion. A call to _send()_ will suspend the sender until the receiver calls _receive()_, and vice versa. When both communicating parties are ready, data is transferred from the sender to the receiver and both can resume their execution.

(i) Exactly one receiver and one sender thread may use the same channel instance. If used by more than one sender or receiver, the behavior of the channel is undefined.

(j) The same channel instance may be used multiple times in order to transfer multiple data packets from the sender to the receiver.

(k) If different packet sizes are used with the same channel, the user has to ensure that the data size of the sender always matches the data size expected by the receiver. It is an error if the sizes in a transaction don’t match.

## Typed Data Channels 

[example](http://www.ece.neu.edu/%7Eschirner/projects/sce/attach/51391805/lect4_example.tar__0.gz)

## Source Code

The implementation of  all the  specc channel is available at  $SPECC/import