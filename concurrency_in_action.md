# Sharing data between threads

## Problems with sharing data between threads

If all shared data is read-only, there's no problem, because the data read by one thread is unaffected by whether or not another thread is reading the same data.

### Race Conditions

Race conditions means that what I get depends on the relative ordering of two threads. C++ defines data race to mean specific type of data race that arises because of concurrent modification to a single object.

### Dealing with race conditions

1. Protection Mechanism, make sure that only the thread performing a modification can see the intermediate states where the invariants are broken.
2. Modify the deisgn such that the modifications are done as a series of indivisible changes, each of which preserves the invariants.
3. Software Transactional Memory, doing something privately and commiting it in a single step.

## Mutex

The Thread Library then ensures that once one thread has locked a specific mutex, all other threads that try to lock the same mutex have to wait until the thread that successfully locked the mutex unlocks it.

Mutex is also not flawless, it sometimes protect too much or too less data, and sometimes it can cause deadlock.

By the idea of RAII, usually we want to use something like `std::lock_guard`.

There is a security hole: Any code that has access to that pointer or reference can now access (and potentially modify) the protected data without locking the mutex.

So what should we do? 1. We should not define member function that return pointer or reference 2. We should not define function that will implicitly call user-supplied function.
The essential principle would be just dont try to pass the pointer or reference to the outside world.

### Spotting race conditions inherent in interface

For example, stack, suppose that inside every member function I add lock to protect. Still, there will be gap between size() function and pop() function, so your size() function can return incorrect result.

What about imitating python and make pop() function pop and return the top at the same time? This operation get rid of the gap. But there is a potential issue: the return of the element might fail due to resource usage, thus you lost the data forever.

Author here gave very detailed explanation. He choose to 1. make lock cover greater gulunarity. 2. return a shared pointer when pop, thus remove the copy throw exception problem

## Deadlock

Happens when each thread has one mutex and is waiting for the other.

A common way to avoid that is always lock the mutex in the same order.

But this could still have some order problem. A solution is to use std::lock

```cpp
std::lock(lhs.m, rhs.m);                                    // 两把一起锁
std::lock_guard<std::mutex> lock_a(lhs.m, std::adopt_lock); // 接管，负责解锁
std::lock_guard<std::mutex> lock_b(rhs.m, std::adopt_lock); // 接管，负责解锁
```

Or if you are using C++17, you can just use std::scoped_lock
