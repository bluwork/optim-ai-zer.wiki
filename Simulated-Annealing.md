## Optimization method inspired by physics
* starts with a random solution
* uses variable representing the temperature which start high and gradually gets lower.

* cost is calculated before and after the change, and the costs are compared:

* new cost is lower - new solution becomes the current solution - similar to hill climbing

* new cost is higher - new solution can still become the current solution with a certain probability.

* temperature: willingness to accept a worse solution

#### Formula: p=e^((-highcost-lowcost)/temperature)
when starts, temperature is very high, exponent is near 0, probability is almost 1
when temperature decreases, the difference between the high cost and the low cost becomes more important: bigger diff - lower probability