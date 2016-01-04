# Function tradeGraphs()
_(re-named to tradeGraphs_asp() in rfintools)_

***

1. Fixed NA coloring issue
2. Added rainbow palette
3. Added other experimental palettes

## Details:
NA values (caused by paramset constraints) were "eating away" palette color as rank() assigns NA highest ranks by default. Fixed.
### Results:

### The standard 'heat colors' palette
_### before_
![before](https://usercontent.irccloud-cdn.com/file/dwmgR3fM/)
_### after_
![after](https://usercontent.irccloud-cdn.com/file/1rQZn3ls/)

### the new 'rainbow' palette
_### before_
![before](https://usercontent.irccloud-cdn.com/file/BXZKKIgx/)

_### after_
![after](https://usercontent.irccloud-cdn.com/file/Z9FXWhzA/)

## Note
It must be noted that the changes in 'height' on the graph are not as dramatic. They are forced through the 'rank()' function. The actual mapping of the z dimension of the dataset on the palette would look as follows:

![](https://usercontent.irccloud-cdn.com/file/0vVWwVbl/)