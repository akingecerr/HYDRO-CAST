# Forecast origin and baseline selection

## Two clocks

Define an issue time $T$ and the target delivery hour $t$. The forecast horizon is $t-T$. The latest available observation may precede $T$ because reporting takes time.

Consider an illustrative noon issue time on Monday. Tuesday at 09:00 can use Monday at 09:00 if the value has been published. Tuesday at 18:00 cannot use Monday at 18:00. Both forecasts belong to the same schedule.

## A fair comparison

1. Store the delivery timestamp and the time each observation became available. Fix time zone and interval conventions.
2. For each target hour, choose the latest already published value for the same hour of day. Record its age.
3. Fit each model using a rolling origin and only information available at issue time. Fit transformations separately within each training period.
4. Evaluate identical delivery hours across models. Report missing hours and results by horizon.

For hourly energy in MWh, mean absolute error retains the units of the target. Compare paired absolute errors against the baseline and group uncertainty estimates by delivery day. A negative mean difference favours the candidate when the baseline error is subtracted from the candidate error.
