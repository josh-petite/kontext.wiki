Welcome to the kontext wiki! You can find links to important wikis here. Hope you find this useful.

## Tools required

- Maven `sudo apt-get install maven`
- Cassandra - [[Cassandra Installation|cassandra-installation]]

## Setup and configuration

- Clone the repository and run `mvn package -DskipTests`. This command shall download the required dependencies and have them available for development usage.

- Before running tests, do the following
* Start cassandra (as a service preferably or as a process)
* Run `mvn package`

## Design notes
- [[Corpuses]]
- [[Control Flow]]