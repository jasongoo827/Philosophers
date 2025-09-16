# Dining Philosophers Problem

![Philosophers Demo](assets/philo.gif)

## Overview

This project is an implementation of the classic **Dining Philosophers Problem**, a fundamental computer science problem that illustrates synchronization issues and techniques to resolve them. The implementation focuses on concurrent programming using threads and mutexes to prevent deadlocks and ensure proper resource management.

## The Dining Philosophers Problem

The Dining Philosophers Problem is a classic synchronization problem designed by Edsger Dijkstra in 1965. It demonstrates the challenges of allocating limited resources among multiple processes without deadlock or starvation.

### Problem Description

- Five philosophers sit at a round table with five forks between them
- Each philosopher alternates between thinking and eating
- To eat, a philosopher needs both the left and right fork
- After eating, the philosopher puts down both forks and starts thinking again
- The challenge is to design a protocol that prevents deadlock and starvation

## Project Goals

- **Concurrency Control**: Implement proper thread synchronization using mutexes to manage shared resources (forks)
- **Deadlock Prevention**: Design an algorithm that prevents circular wait conditions, ensuring the program never enters a deadlock state
- **Resource Management**: Efficiently manage fork allocation to minimize waiting time while preventing starvation
- **Performance Optimization**: Minimize delays and maximize concurrent execution while maintaining thread safety

## Implementation Features

- Multi-threaded simulation with pthread library
- Mutex-based fork management
- Real-time monitoring of philosopher states
- Configurable simulation parameters
- Death detection system
- Optional meal count limitation

## Building the Project

```bash
# Clone the repository
git clone <repository-url>
cd Philosophers

# Build the project
cd philo
make

# Clean object files
make clean

# Clean everything (including executable)
make fclean

# Rebuild from scratch
make re
```

## Usage

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

### Parameters

- `number_of_philosophers`: Number of philosophers and forks (minimum 1)
- `time_to_die` (ms): Time a philosopher can survive without eating
- `time_to_eat` (ms): Time it takes for a philosopher to eat
- `time_to_sleep` (ms): Time a philosopher spends sleeping
- `number_of_times_each_philosopher_must_eat` (optional): Simulation stops when all philosophers have eaten this many times

### Examples

```bash
# 5 philosophers, 800ms to die, 200ms to eat, 200ms to sleep
./philo 5 800 200 200

# 4 philosophers, each must eat 3 times
./philo 4 410 200 200 3

# Testing with 1 philosopher (edge case)
./philo 1 800 200 200

# Stress test with many philosophers
./philo 200 800 200 200
```