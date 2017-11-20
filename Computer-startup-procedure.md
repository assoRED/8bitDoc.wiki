Just powering a CPU puts it in some kind of "zombie state". The CPU needs to be reseted at least once to start normal operation.

The z80 needs to see an activated (on low) signal on it's reset pin. however, this operation isn't instantaneous. Documentation tells us that the reset signal should be present for at least 3 full CPU cycles to work.
