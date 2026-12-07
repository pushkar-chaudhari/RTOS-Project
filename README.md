# RTOS-Project

Today's drones rely on one flight controller to do
everything-flying, checking for obstacles, and catching
faults.
If that single controller glitches, lags, or misses
something, there's no system watching it.
RTOS (Real-Time Operating Systems) let us run safety
critical checks like fault monitoring on a strict,
guaranteed schedule, separate from the main
controller.
Our approach: integrate control and safety monitoring
across separate, independent nodes, so a failure in one
doesn't take down the whole system.
