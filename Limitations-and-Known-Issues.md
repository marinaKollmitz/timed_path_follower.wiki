# (no) Collision Checking

The timed path follower is only concerned with following a given, time dependent path as closely as possible. It does not perform any collision checking.

# Oscillation

The controller might oscillate if the path error is to big (or if the controller gains are not appropriate), causing it to deviate even more from the path. This can be also be a problem if the estimated robot pose "jumps" to different hypothesis because the localization is not converged. Since the planner does not perform collision checking, it can happen that the robot hits an obstacle. If the distance to the path is too big, the path follower sends a replanning request (empty service call to "move_base/replan").   