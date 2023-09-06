Welcome to the MD5 wiki!

The objective of this assignment was to find a 10-digits number that, when hashed using the MD5 algorithm, produces a specific target hash value.

# **Methodology for Finding the Number Matching the MD5 Hash:**

### *Server Setup:*

* A central server is set up to manage the entire process.
* Responsibilities for distributing the range of values to be tested to multiple client connections are assigned to the server.

### *Client-Server Communication:*

* Clients establish connections to the server, creating a network communication channel.
* The server divides the range of numbers to be tested into smaller, manageable segments and allocates each segment to connected clients.

### *Client Processing:*

* On the client side, a hashing algorithm is employed to iterate through the assigned range of numbers.
* For each number within the range, the client computes its MD5 hash.
* The calculated MD5 hash is then compared with the target MD5 hash value provided by the server.

### *Matching Hashes:*

* When a client identifies a number whose MD5 hash matches the target hash, it promptly transmits the discovered number to the server.

### *Server Coordination:*

* Upon reception of a matching number from a client, the server takes the following actions:
  - Notifies all other connected clients to cease their computations, thereby preventing redundant calculations.
  - Communicates the successful outcome to the assignment and terminates the further distribution of values.

### *Result Reporting:*

* The server assembles the results provided by the clients and reports the number that successfully corresponds to the target MD5 hash.

### *Completion and Evaluation:*

* The assignment attains completion status once one of the clients discovers and reports the target number.
* Evaluation encompasses the analysis of the system's efficiency and performance, encompassing the time taken to ascertain the number and any insights derived during the process.

This methodology illustrates a systematic approach to distributing workload among multiple clients, ensuring an efficient and collaborative pursuit of the number matching the MD5 hash.