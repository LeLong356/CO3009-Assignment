# C6 simulation

This branch imports Khoa's FSM and simulation files from khoatruong2805/co3009-two-road-traffic-light, revision f30ec4b. Existing commits from Minh and Long supply the hardware modules, scheduler and timer.

Build with Python 3 and ARM GCC:

    python Simulation/build_sim.py --bin "<ARM GCC bin directory>"

Open TrafficC6.pdsprj and use firmware/traffic_demo.hex. BT0 selects mode, BT1 advances phase or timing field, and BT2 increments on short release or decrements after holding 0.8 s.

The simulation uses STM32/Core sources and its own GPIO adapter and task registration in sim_main.c. The C6 device header is kept in include for the simulator build. Board task registration and main.c integration remain with Long. The circuit shows modes and timing values on seven-segment displays. Environmental sensor and LCD tests require separate validation.

The four FSM diagrams are in docs/diagrams. Changes here do not establish physical-board results.
