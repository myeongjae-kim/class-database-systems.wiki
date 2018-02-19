# Project4: Join Table

## Table of contents

* [Project4: Join Table](#project4-join-table)
  * [0\. Table of contents](#0-table-of-contents)
  * [1\. Abstract](#1-abstract)
  * [2\. Background knowledge](#2-background-knowledge)
    * [Natural Join](#natural-join)
    * [Sort\-Merge Join](#sort-merge-join)
  * [3\. How to solve](#3-how-to-solve)
    * [Result buffer](#result-buffer)
* [4\. Result](#4-result)
    * [Two 1M Record Tables Join](#two-1m-record-tables-join)

## [1. Abstract](#table-of-contents)

The objective of is project is implementing join function which can do the natrual join.

## [2. Background knowledge](#table-of-contents)

### [Natural Join](#table-of-contents)

Join yields a cartesian product of two tables. Natural Join is a kind of join algorithm. 'Theta join' is widest definition of the join. It just makes carteian product of two tables, and the result is filtered by a condition which is called 'theta'.

'Equi join' is slightly narrow definition of join. It is a kind of the theta join that a condition called 'theta' is equality checking.

'Natural join' is much narrower definition of join. It is a kind of the equi join that the target of equality checking is attributes of same name of each table.

<img src="https://github.com/hrzon/Class_DatabaseSystems/blob/master/img/join_diagram.png" alt="Join Diagram" width="600px">

### [Sort-Merge Join](#table-of-contents)

The sort-merge join is an algorithm to generate joined table. It is used when a join is the equi join. To run sort-merge join, tables already must be sorted. In this project, we will join tables, and a target attribute of equality checking is a primary key.

The index system is B+Tree, so primary keys are already sorted. We will iterate from the first key to the last key of both tables.

## [3. How to solve](#table-of-contents)

- Keys are already sorted.
- Each key is unique.

These two properties make join algorithm simple.

Below is the pseudo code of 'join_tables()'.

```
Find the first matching record
If there is no matching record, return error code.

while(to the end of at least one table) {
  assert(key is same)
  Yield joined record and write it
  
  Find the next matching record
  If there is no matching record, break the loop
}
```

### [Result buffer](#table-of-contents)

The joined record is not directly saved to the disk. First it is stored in the buffer in the memory. If the buffer has no room, than buffer will be flushed.

<img src="https://github.com/hrzon/Class_DatabaseSystems/blob/master/img/result_buffer.png" alt="result_buffer" width="600px">

## [4. Result](#table-of-contents)

#### [Two 1M Record Tables Join](#table-of-contents)

Test Procedure: Open two tables that has 1M records and join the tables.

The buffer of below chart is the result buffer. One buffer size is same with page size (=4096 byte).

| result_buffer_size | average | first_try | second_try | third_try |
| ------------------ | ------- | :-------- | ---------- | --------- |
| 1 Buffer           | 23.50   | 23.2      | 23.46      | 23.84     |
| 2 Buffers          | 12.04   | 12.83     | 11.29      | 12.00     |
| 4 Buffers          | 6.68    | 6.94      | 6.43       | 6.67      |
| 8 Buffers          | 3.64    | 3.37      | 3.72       | 3.83      |
| 16 Buffers         | 2.80    | 2.47      | 3.44       | 2.48      |
| 64 Buffers         | 2.28    | 2.02      | 2.21       | 2.62      |
| 512 Buffers        | 1.86    | 1.96      | 1.9        | 1.73      |

<img src="https://github.com/hrzon/Class_DatabaseSystems/blob/master/img/join_chart.png" alt="1M Join" width="600px">

