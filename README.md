# Network File System

## Assumptions

### Storage Server

- All storage servers know the IP address and port of the naming server.
- Only text files are supported.
- The scripts `setup_ss.py` and `start_ss.py` are provided for testing. Use `make n=5` to create 5 storage server instances.
- Each storage server is assigned a unique port for NFS and client communication, as well as a unique SS_ID. These are listed in `ss_config.txt`. (Port assignment: NFS = 1000 × (i + 1) + 500, Client = 1000 × (i + 1) + 501. Adjust if needed.)
- **Note:** Update the OS name in `start_ss.py` before running.
- Use `make n=3` to start servers, and `make clean n=3` to clean up. Ensure `n` is the same in both commands.
- All communication uses TCP sockets.
- Each file and folder name is unique; no two paths share a common subpath.
- If a file is copied and a file with the same path exists, its data will be overwritten.
- All files must end with `.txt`; folder names must not.
- The trie code for directory structure was adapted from a ChatGPT prompt and customized for this project.
- Backup folders cannot be changed manually.
- Large text files may only be partially backed up if they exceed the request size limit.
- If a storage server is down, its files remain accessible in read-only mode.
- All files and folders have full permissions (0777).
- At least one original or backup storage server is always online.
- The maximum number of paths per storage server is fixed (modifiable via a macro).
- **No file or folder outside the base directory is accessible.**

### Naming Server

- The naming server (NS) listens for new servers and clients on port 2000 using TCP.
- NS only manages directories and text files.
- NS supports up to 100 clients at a time for stability.
- Once there are more than two storage servers, NS stores backups on two other servers, chosen by order of arrival.
- NS maintains redundancy, but very high data change rates may cause loss of redundancy.
- NS acts as a client to storage servers on their dedicated ports.
- NS monitors storage server connections by sending a "PING" every 5 seconds.

### Client

- Data written or appended to a file must always be smaller than the data packet size.

---

## Introduction

### Naming Server

The Naming Server (NS) is the central hub for clients and storage servers. Its main responsibilities include:

- Resolving storage server addresses for client operations like read, write, and info.
- Handling privileged operations (create, delete, copy folders) by sending requests directly to storage servers.
- Ensuring data redundancy and reliability by creating and updating backups.
- Supporting concurrent requests from multiple clients.

### Storage Server

Storage Servers (SS) are the backbone of the distributed file system. They:

- Handle the physical storage and retrieval of files and folders.
- Ensure data persistence and integrity.
- Distribute data across multiple servers for better performance, scalability, and fault tolerance.

### Client

The client provides a user interface to interact with the Network File System. Features include:

- Sending requests such as read, write, append, and more.
- Robust error handling.
- Support for multiple concurrent clients.
- A built-in manual (MAN page) for command usage.

---

## Implementation

### Flow of Control

#### Naming Server

- Initializes parameters and binds to port 2000.
- Registers storage servers and stores their details (IP, ports, accessible paths).
- After registration, clients can connect and send requests. Each request is handled in a new thread.
- Each storage server is monitored by a dedicated thread that sends periodic "PING" requests.
- Each client is assigned a unique client_id.
- A separate thread manages backups and synchronization.
- After each request, the client receives a status code.
- NS supports requests like read, write, create/delete file/folder, list, and info.
- Communicates with storage servers over TCP.
- Uses predefined error codes.
- Implements LRU caching for efficiency.
- Uses a trie for efficient path lookup.
- Logs all TCP communication to `logs.txt`.

#### Storage Server

- On startup, receives a list of accessible paths as command-line arguments.
- Determines inaccessible paths (all paths in the root directory tree except those provided).
- Registers with the NS.
- Starts two threads to listen for client and NFS requests.
- Each incoming request is handled in a new thread, up to a concurrency limit.
- Processes requests and sends ACK or error codes. Backup operations are asynchronous and do not send ACKs.

#### Client

- Gathers user input, determines request type, and processes it.
- For read, write, append, and info, the client gets the storage server's IP and port from NS, then communicates directly with the server.
- For copy, create, delete, and list, the client communicates with NS.
- The MAN command provides a guide to all commands.

---

### Backup and Redundancy

- NS runs a dedicated thread to ensure each storage server is backed up on two other servers.
- When a server disconnects, NS synchronizes backup files.
- Any changes (add/delete paths) are propagated to backups.
- All modifying requests (write, create, delete) are replicated to backups for redundancy.

### Dynamic Path Updates

- On startup, SS receives accessible paths. All other paths in the root directory are considered inaccessible.
- A background thread in SS checks for new or deleted paths every 5 seconds and updates NS accordingly.

### Bookkeeping

- All communication between client/NS and SS/NS is logged in `logs.txt`.
- Logs can be printed by pressing Ctrl+Z.
- Logging helps with debugging and anomaly detection.

### LRU Caching

- NS maintains a cache (array of structs) for successful requests.
- On a cache hit, the entry is moved to the end (queue behavior).
- On a miss, the oldest entry is removed and the new one is added.

### Efficient Search

- A trie data structure is used to store file paths for each SS.
- The search function returns the SS ID for a given path, or 0 if not found.
- Trie uses lazy deletion.
- Each node has 256 children (one for each ASCII character).

### Handling Multiple Clients

- A global linked list tracks files currently being written/appended.
- Write/append requests check this list; if the file is busy, access is denied.
- After the operation, the path is removed from the list.
- Read/info requests also check this list and deny access if the file is being written.

---

## Request Formats and Descriptions

### READ

- **Format:** `READ <file path>`
- **Description:** Reads data from a text file. The client requests the file from NS, which returns the SS IP and port. If the SS is down, a backup is used. The client then reads the file in chunks from the SS.

### WRITE

- **Format:** `WRITE <file path>`
- **Description:** The client requests the SS IP and port from NS, then sends the data to be written. SS writes the data and sends an ACK or error.

### APPEND

- **Format:** `APPEND <file path>`
- **Description:** Same as WRITE, but data is appended to the file.

### CREATE FILE

- **Format:** `CREATE FILE <path> <file name>`
- **Description:** The client requests NS to create a file. NS finds the SS for the path and forwards the request. If the path doesn't exist, an error is returned.

### CREATE FOLDER

- **Format:** `CREATE FOLDER <path> <folder name>`
- **Description:** Same as CREATE FILE, but for folders.

### DELETE FILE

- **Format:** `DELETE FILE <path>`
- **Description:** The client requests NS to delete a file. NS checks accessibility and forwards the request to the SS and its backups.

### DELETE FOLDER

- **Format:** `DELETE FOLDER <path>`
- **Description:** Same as DELETE FILE, but deletes all contents recursively.

### COPY FILE

- **Format:** `COPY FILE <source path> <destination path>`
- **Description:** The client requests NS to copy a file. NS gets the file content from the source SS and writes it to the destination SS and backups.

### COPY FOLDER

- **Format:** `COPY FOLDER <source path> <destination path>`
- **Description:** The client requests NS to copy a folder. NS copies all files and directories from source to destination.

### INFO

- **Format:** `INFO <path>`
- **Description:** Returns file size, modification date, and permissions for a text file.

### LIST

- **Format:** `LIST`
- **Description:** Lists all currently accessible paths (read-only if the SS is down).

### MAN

- **Format:** `MAN`
- **Description:** Shows syntax and usage for all client commands.

### EXIT

- **Format:** `EXIT`
- **Description:** Exits the client.

---