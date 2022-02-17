The program featured in the code section of this Github page is a demonstration of the applications of both Flocking Steering as well as Obstacle Avoidance behavior. To learn more about the obstacle avoidance behavior, please see the page linked in the Obstacle Avoidance tab on the right. To learn more about Flocking Steering, please read below.

In general, the term 'Flock' is referring to the behavior of animals such as birds as they fly through the sky. In AI, these birds would be referred to as boids and these boids would be implementing the flocking steering behavior. Flocking steering itself is actually a combination of three different steering behaviors; Cohesion, Separation, and Group Alignment.

# Cohesion:
The Cohesion behavior tries to locate the "average position" of a group of boids within a specific radius of each other. If these boids are close enough to each other, they will try to cohere with the group and stay within close proximity of each other.

# Separation:
The Separation behavior is really a computation interpretation of social distancing. When a set of boids are within a specific radius of each other, if they begin to drift and become closer to each other, separation will have them try and disperse and will not allow them to get too close to each other.

# Group Alignment:
The Group Alignment behavior sets up the boids to have either or both a similar facing direction or a similar velocity. This behavior generally makes it so that a group of boids within a specific radius of each other will travel at the same speed and in the same direction.

When these three behaviors are mixed together, the result is what is known as Flocking Steering. Each of these behaviors are also generally given weights that can be adjusted so as to favor one behavior over the others, or two behaviors over one, or to find a good balance of all three. It is also common to have the distance and the angle  for determining neighbors to also be adjustable.