# Distributed Matrix Multiplication with Python Sockets

This project demonstrates how a matrix multiplication task can be divided between computers connected over a local network. It uses Python's built-in socket, JSON, and threading modules, so no third-party packages are needed.

The program works with two 20 × 20 matrices. It first calculates the product on one machine, then performs the distributed calculation and checks whether both results are identical. Execution times are also displayed for comparison.

## Project files

| File | Responsibility |
|---|---|
| `main.py` | Acts as the coordinator. It creates the matrices, runs the local calculation, assigns work to remote worker(s), combines the returned results, and compares execution times. |
| `worker.py` | Runs on a worker computer, waits for a connection, calculates the assigned portion of the matrix product, and returns the partial result. |
| `common.py` | Provides shared matrix-multiplication and message-transfer functions used by the coordinator and worker. |

## Requirements

- Python 3.7 or later
- Two computers connected to the same Wi-Fi network or LAN (for a network test)
- No additional Python packages

## Running the project on two computers

### 1. Prepare both computers

Copy `main.py`, `worker.py`, and `common.py` into the same project directory on both computers. Make sure both machines are connected to the same network.

### 2. Find the worker computer's IP address

On the computer that will run `worker.py` (System 2), open a terminal and check its local IP address:

- Windows: `ipconfig`
- Linux: `ip a` (or `ifconfig`, if available)
- macOS: `ifconfig`

Use the IPv4 address of the active network connection. For example: `192.168.1.15`.

### 3. Permit network communication

Allow Python to accept incoming connections on port `5000` through the firewall of System 2. If a different port is selected, allow that port instead.

### 4. Start the worker

On System 2, open a terminal in the project directory and run:

```bash
python worker.py
```

The worker listens on port `5000` by default. To use another port, provide it as an argument:

```bash
python worker.py 5001
```

### 5. Start the coordinator

On System 1, run the coordinator and provide the worker's IP address:

```bash
python main.py 192.168.1.15
```

A custom port can also be specified:

```bash
python main.py 192.168.1.15 5001
```

In this configuration, System 1 calculates the first half of the matrix result locally, while the worker calculates the remaining half. The coordinator then joins the two parts.

## Using two worker computers

To send one half of the work to each of two worker machines, start `worker.py` on both machines. Then run the coordinator with both worker addresses:

```bash
python main.py 192.168.1.15:5000 192.168.1.16:5000
```

In this mode, the two workers calculate separate portions of the result and the coordinator combines them.

## Testing on a single computer

The network communication can be tested on one computer by opening two terminal windows.

In the first terminal, start the worker:

```bash
python worker.py
```

In the second terminal, start the coordinator and use the loopback address:

```bash
python main.py 127.0.0.1
```

## Output

The coordinator displays whether the single-machine and distributed results match, along with the execution time for each approach. The distributed timing includes network connection and data-transfer overhead, as well as computation and result collection. For a small 20 × 20 matrix, this overhead may make the distributed run slower than the local calculation.

## Implementation note

Communication between the coordinator and worker is implemented with Python TCP sockets. Matrix data is encoded as JSON and sent with a four-byte message-length prefix so the receiver can read each complete message. This project is a socket-based distributed-computing demonstration; it does not use MPI.