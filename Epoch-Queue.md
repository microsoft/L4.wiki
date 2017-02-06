## How Epoch Queue works

Epoch Queue is an array where its index represents time (epoch time), _t<sub>i</sub>_, which is always increasing. Its value represents reference counts at _t<sub>i</sub>_.

In the following code, when _GetContext()_ is called, the reference count at that epoch time is incremented by 1. Note that this requires a lock for a brief time, but after this, any _Get()_ calls on any hashtables are lock-free. 
```cpp
    L4::LocalMemory::HashTableService service;

    // Add hash tables, etc.

    auto context = service.GetContext();
    auto& hashTable = context[hashTableIndex];
    auto record1 = hashTable.Get(...);
```
Now, let's assume that the _record1_ in the above code gets deleted by another thread at the same epoch time. This record is not deleted from the memory (but it's immediately invisible from the hash table, meaning another _Get()_ on this record will return an empty record) until reference count becomes zero (when the _context_ object gets destroyed). Therefore, _record1_ above is guaranteed to point to the correct record.