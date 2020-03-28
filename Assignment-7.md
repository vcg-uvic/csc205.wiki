For this assignment you will be given partially completed *skeleton* code that contains some of the logic you will need. All areas that you need to add or modify code to to complete the assignment requirements will be marked with a `TODO` comment and some more specific instructions. It is not necessary to add or modify code outside these sections.

# Tasks

## (3 mark) Build the Hough Transform Accumulator

The accumulator is a discrete set of bins where each bin represents one possible line as parameterized by `r` and `theta` as described in the slides.
You should compute the values of the accumulator such that each bin counts the number of given `(x, y)` points that intersect the bin's corresponding line. You do this by "voting", where you compute the sinusoid curve in the line parameter space that corresponds to each point and increment the bin where each point on the curve falls.

### (Bonus mark)

An implementation of the above which loops through parameter values individually will be very slow. You will receive a bonus mark for implementing this using numpy functions without loops. (HINT: there is a clever way to apply `np.histogram` for this)

## (3 marks) Perform Non-maximum Suppression

Write code that will apply non-maximum suppression to the accumulator and return a map with non-zero bins only where the corresponding accumulator bin was strictly the largest of its 3x3 neighbourhood.

### (Bonus mark)

As before, this part is slow with loops, so a bonus mark is available for avoiding them. (HINT: [`order_filter`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.order_filter.html))

# Resources

See the Hough Transform slides for an overview of the algorithm.

As before, there are some numpy functions that could make your life a lot easier:

 - `np.cos` / `np.sin`
 - `np.histogram`
 - `np.stack`
 - `np.linspace`
 - `np.linalg.norm`
