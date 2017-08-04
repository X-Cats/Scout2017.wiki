# Recency Bias

One of the more unique aspects of the scouting system, recency bias provides a more intelligent average of a teams performance than a straight mean might represent. Instead of taking the mean of each data point the system weights each data point according to which match it takes place in. The weights range from 1.0 to 2.0, and after the weighted average is taken a modifier is applied to the value to bring it back to a reasonable range.

# The Algorithm Itself

