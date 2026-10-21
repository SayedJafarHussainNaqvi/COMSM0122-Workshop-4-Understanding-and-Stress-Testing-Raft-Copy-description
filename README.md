# Raft Consensus Simulation Lab

## Overview

An educational JavaScript simulator for exploring the Raft consensus algorithm under normal and failure conditions.

## Requirements

- Node.js version 18 or newer
- npm

## Installation

Run the following command:

    npm install

## Running Scenarios

    npm start
    npm run election
    npm run heartbeats
    npm run leader-failure
    npm run replication
    npm run follower-failure
    npm run majority-lost
    npm run partition
    npm run recovery
    npm run hardening

## Scenarios Covered

1. Leader election
2. Heartbeat maintenance
3. Leader failure and re-election
4. Log replication
5. Follower failure
6. Loss of majority
7. Network partition
8. Log recovery
9. Operational hardening

## Main Components

- node.js: Raft node roles and state
- term.js: Term management
- logEntry.js: Log entry representation
- network.js: Network simulation
- cluster.js: Cluster and majority management
- simulator.js: Simplified consensus logic
- scenarios/: Individual workshop exercises

## Limitations

This is a simplified educational simulator, not a production-ready Raft implementation.

## Workshop

Fundamentals of System Security (COMSM0122)

Workshop 4: Understanding and Stress-Testing Raft
