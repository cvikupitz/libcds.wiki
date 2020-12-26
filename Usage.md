

### Enumerations

Defined under the *cds_common.h* header file are some enumerations used in the library that are worth noting. Many of these enumerations are used as return values in most of the API calls for all of the data structures. More detail on this is outlined in below sections.

##### Booleans

The *Boolean* enumeration is used as a return value for operations whose result can be described as true or false (or where the outcome can only be one of two things). The boolean is mostly used for syntactic sugar and can be used to make basic conditionals in C more readable. In basic C, the value 0 is considered false, and !0 is considered true, so the boolean *FALSE* can be used in place of 0, and *TRUE* for !0.

| Name    | Description                           |
| ------- | ------------------------------------- |
| *FALSE* | The condition is regarded as 'false'. |
| *TRUE*  | The condition is regarded as 'true'.  |

##### Statuses

| Name             | Description |
| ---------------- | ----------- |
| *OK*             |             |
| *INSERTED*       |             |
| *REPLACED*       |             |
| *ALREADY_EXISTS* |             |
| *STRUCT_EMPTY*   |             |
| *STRUCT_FULL*    |             |
| *ITER_END*       |             |
| *INDEX_INVALID*  |             |
| *NOT_FOUND*      |             |
| *ALLOC_FAILURE*  |             |

### Constructors

### Destructors

### Clearing

### isEmpty, isFull, size, capacity

### Arrays

### Iterators

### Examples

