## Function tradeGraphs()
_re-named to tradeGraphs_asp() in rfintools to avoid confusion_

### Work done:
1. Adjusted the scale of the 'y' axis so the aspect ratio of the x and y axes is proportional to the ranges of an analyzed parameters. The bounding box of the graph was a 'forced' cube in the past regardless of the number of parameters along each axis.
2. Fixed NA coloring issue
`NA values (caused by paramset constraints) were "eating away" palette color values as rank() assigned highest ranks to NA values by default. Fixed. Now graphs with NAs have equal shares of each color.`
3. Added rainbow palette
4. Added other experimental palettes

### Demo:

**The standard 'heat colors' palette**
* _before_
![before](https://usercontent.irccloud-cdn.com/file/dwmgR3fM/)
* _after_
![after](https://usercontent.irccloud-cdn.com/file/1rQZn3ls/)

**The new 'rainbow' palette**
* _before_
![before](https://usercontent.irccloud-cdn.com/file/BXZKKIgx/)

* _after_
![after](https://usercontent.irccloud-cdn.com/file/Z9FXWhzA/)

## Note
Changes in the 'graph height' are not as dramatic as they appear. Colors are forced through the 'rank()' function so all colors of the palette 'participate' in coloring the graph (and only once). A range of the 'z' values of the dataset rescaled to match the range of the palette hue values would look as follows:

![](https://usercontent.irccloud-cdn.com/file/0vVWwVbl/)