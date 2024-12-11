# Summary

On the highest level, the _debris_cover_ module is structured like any other IGM module: _initialize_, _update_, _finalize_.
The module is found in the process modules and in its origin is a modification of the _particles_ module. It completely integrates and modifies the contents of the _particles_ module, so only one of the two should be active.

# Initialize

Seeding grid (_state.gridseed_) and temporally variable debris input array are initialized in the function _initialize_seeding_ based on conditions defined by the user.

Debris cover thickness is initialized as zeros tensor with the same size as _state.usurf_.


# Update

## deb_particles
Seeding of new particles, updating positions of existing particles, and removing immobile off-ice particles (optional).

## deb_thickness
Evaluation of particles and their assigned volume (from debris input array) to distribute a debris thickness over the pixel. Updates the _state.debthick_ variable accordingly.

## deb_smb
Modifies surface mass balance (SMB) from user-defined SMB module (default: _smb_simple_) at every pixel depending on debris thickness.




