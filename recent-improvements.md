# Function tradeGraphs(): (re-named to tradeGraphs_asp() in rfintools)
1. Fixed NA coloring issue
2. Added rainbow palette
3. Added other experimental palettes

## Details:
NA values (caused by paramset constraints) were eating away palette colors. Fixed.
### Results:

### the standard 'heat colors' palette
### before
![before](https://usercontent.irccloud-cdn.com/file/dwmgR3fM/)
### after
![after](https://usercontent.irccloud-cdn.com/file/1rQZn3ls/)

### the new 'rainbow' palette
### before
![before](https://usercontent.irccloud-cdn.com/file/BXZKKIgx/)

### after
![after](https://usercontent.irccloud-cdn.com/file/Z9FXWhzA/)

## Note
It must be noted that the changes in 'height' on the graph are not as dramatic. They are forced through the 'rank()' function. The actual mapping of the z dimension of the dataset on the palette would look as follows:

![](https://usercontent.irccloud-cdn.com/file/0vVWwVbl/)