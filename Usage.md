

This section contains an overview of some of the common enumerations used in the library, along with some descriptions on how most data structures can be constructed, destructed, cleared, as well as many other common operations shared among the data structures.

### Enumerations

Defined under the *cds_common.h* header file are some enumerations used in the library that are worth noting. Many of these enumerations are used as return values in most of the API calls for all of the data structures. More detail on this is outlined in below sections.

##### Booleans

The *Boolean* enumeration is used as a return value for operations whose result can be described as true or false (or where the outcome can only be one of two things). The boolean is mostly used for syntactic sugar and can be used to make basic conditionals in C more readable. In basic C, the value 0 is considered false, and !0 is considered true, so the boolean *FALSE* can be used in place of 0, and *TRUE* for !0.

| Name    | Description                           |
| ------- | ------------------------------------- |
| *FALSE* | The condition is regarded as 'false'. |
| *TRUE*  | The condition is regarded as 'true'.  |

##### Statuses

For many of the operations, a simple true/false return value may not be enough to describe the result of the operation. For example, if an operation fails, a simple false value won't really describe the reason the operation failed in the first place. The operation could have failed due to a failed ```malloc()``` call, or the caller may have passed an invalid index, or the item could not be found. Therefore, many of the data structure operations return a *Status* enumeration. Each of these statuses and what they represent are listed below:

| Name             | Description                                                  |
| ---------------- | ------------------------------------------------------------ |
| *OK*             | Operation was successful and no additional checks are needed. |
| *INSERTED*       | Status reserved for the *put()* method for the HashMap and TreeMap. Indicates that the key-value entry did not exists before the insert operation, but has now been successfully inserted. |
| *REPLACED*       | Status reserved for the *put()* method for the HashMap and TreeMap. Indicates that the key-value entry does exist before the insert operation, and the new specified value has successfully replaced the old value. |
| *ALREADY_EXISTS* | Operation could not be completed due to an already existing entry in the structure. This is for set-like structures where only one of a kind elements are allowed, but the caller has attempted to insert an identical item. |
| *STRUCT_EMPTY*   | Operation could not be completed due to an empty structure. This is most common for retrieval and removal operations on empty structures that have no elements to search, retrieve, or delete. |
| *STRUCT_FULL*    | Operation could not be completed due to a full structure. This is most common for insertion operations on structures that have a capacity on the number of elements it may contain at once. |
| *ITER_END*       | The previous call to *iterator_next()* did not yield an item since the current iteration has ended. |
| *INDEX_INVALID*  | Operation could not be completed due to an invalid index specified. This is for data structures whose elements may be accessed via a specified array index. The index a caller may specify could fall outside the valid range (i.e. the value is below 0 or greater than the largest index allowed). |
| *NOT_FOUND*      | Operation could not be completed due to a missing entry. This is for structure operations where a caller may search for a specific item that does not exist. Think of a key missing in a HashMap, an entry not found in a set, etc. |
| *ALLOC_FAILURE*  | A call to any of the dynamic memory allocator methods (i.e. *malloc()*, *realloc()*, etc.) has failed during instantiation, additions, resizing, or any other operation that requires allocating heap memory. |

### Constructors

### Destructors

### Clearing

### isEmpty, isFull, size, capacity

### Arrays

### Iterators

### Examples

