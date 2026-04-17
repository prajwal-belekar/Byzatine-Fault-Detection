# Lamport Byzantine Generals Simulator

This project is a single-file HTML application that visualizes a simplified version of Lamport's Byzantine Generals problem. It lets you initialize a network of nodes, inject a Byzantine fault, and run the agreement process while watching the message flow, vote matrix, logs, and consensus result update in real time.

## What it does

- Creates a ring-like network of nodes on a canvas
- Marks Node 0 as the commander
- Lets you inject a faulty Byzantine node
- Simulates Lamport-style message broadcast and peer relay
- Builds a vote matrix to help identify suspicious nodes
- Displays system logs, node status, and consensus outcome

## How to use it

1. Open `new.html` in a web browser.
2. Set the number of nodes if you want to change the network size.
3. Click `Initialize` to create the network.
4. Click `Inject fault` to corrupt one safe node.
5. Click `Run Lamport` to start the simulation.
6. Use `Reset` to return the network to a clean state.

## Controls

- `Nodes`: Chooses how many nodes to create, from 4 to 16
- `Initialize`: Builds a fresh network
- `Inject fault`: Randomly turns one safe node into a Byzantine node
- `Run Lamport`: Runs the agreement and detection simulation
- `Reset`: Restores all nodes to their original state
- `Speed`: Adjusts animation and simulation timing

## Interface layout

- Left panel: node registry, network statistics, and detection progress
- Center panel: animated network canvas, tooltips, and action buttons
- Right panel: algorithm summary, vote matrix, and system log

## Implementation notes

- The app is built with plain HTML, CSS, and JavaScript
- It does not require a build step or external dependencies
- The simulation includes a simplified fault-detection model for visualization purposes
- The fault-tolerance rule shown in the UI is `n >= 3f + 1`

## File structure

- `new.html`: Main simulator page containing styles, layout, and script logic
- `README.md`: Project overview and usage instructions

## Browser notes

Best viewed in a modern desktop browser. For the best experience, keep JavaScript enabled and use a browser with standard Canvas support.
