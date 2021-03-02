### Plot Arguments

#### Plot Arguments
- Barmode : One of `group`, `overlay` or `relative`. In `relative` mode, bars are stacked above zero for positive values and below zero for negative values. In `overlay` mode, bars are drawn on top of one another. In `group` mode, bars are placed beside each other.
- Bar Normalization : One of `fraction` or `percent`. If `fraction`, the value of each bar is divided by the sum of all values at that location coordinate. `percent` is the same but multiplied by 100 to show percentages. `None` will stack up all values at each location coordinate.
- Plot start direction : One of `counterclockwise` or `clockwise`. Sets the direction in which increasing values of the angular axis are drawn.
- Plot start angle : Sets start angle for the angular axis, with 0 being due east and 90 being due north.
- Plot font size : Sets the font size for axis labels
- Polar bargap : Gap between bars
- Polar background color : Background color of the plot inside the main circle
- Central circle size : Size of innermost circle
- Paper background color : Background color of the plot outside the main circle

#### Angular Axis Arguments
- Angular line represents the outermost circle line
- Angular tick labels represent the labels for each bar
- Angular gridwidth represents the thickness of the lines forming the angular grid and takes values between **0** and **infinity**
- Angular linewidth represents the thickness of the *Angular line* and takes values between **0** and **infinity**
- Angular tick angle represents the angle at which the tick labels are displayed 
- Angular tick direction represents the direction in which angular ticks are displayed i.e **inwards** or **outwards**. An empty values hides the ticks.

#### Radial Axis Arguments
- Radial line represents the vertical line at 90 degrees of the plot. Often used to display the radial scale
- Radial visibility allows to set on/off parameters like `Radial line` and `Radial grid` all at once
- Radial tick labels show the scale of the values in each bar
- Radial gridwidth sets the thickness of lines forming the radial grid and takes values between **0** and **infinity**
- Radial linewidth represents the thickness of the *Radial line* and takes values between **0** and **infinity**
- Radial Angle represents the angle at which the *Radial line* is displayed. The default 90 degrees displays a vertical line
- Radial tick angle is the angle at which radial tick labels are displayed
- Radial tick direction represents the direction in which angular ticks are displayed i.e **inwards** or **outwards**. An empty values hides the ticks.