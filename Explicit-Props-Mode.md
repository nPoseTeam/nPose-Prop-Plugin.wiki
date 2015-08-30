Props can be rezzed in an explicit fashion and will stay rezzed until explicitly told to derez.  Rezzing explicit props are exactly the same a normal props except the notecard line will contain the optional 'explicit' parameter.

* To automatically rez a prop when selecting a pose set simply add an additional [PROP](https://github.com/HowardBaxton/nPose/wiki/NC-Contents#prop) line in the same notecard as the [SET](https://github.com/HowardBaxton/nPose/wiki/Menu-System#set) and include the optional "explicit" parameter in that PROP line.
Now this prop will rez when the pose set is selected from the menu and will not die until explicitly told to die.

* To manually rez a prop, create a [BTN](https://github.com/HowardBaxton/nPose/wiki/Menu-System#btn) type notecard which contains the [PROP](https://github.com/HowardBaxton/nPose/wiki/NC-Contents#prop) line and inclued the optional "explicit" parameter in that PROP line.
Now the prop will be rezzed on demand from a menu button click and will not die until explicitly told to die.

To remove the explicit prop, find a suitable event within the scope of the build to issue the die command.  See [PROP](https://github.com/HowardBaxton/nPose/wiki/NC-Contents#prop) here for more details.

Explicit props (like all props) will automatically dies if the parent (rezzing) build no longer exists in the same region.

