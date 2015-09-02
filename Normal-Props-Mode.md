Props can be rezzed in association with a pose set automatically or manually and will be derezzed upon changing to another pose set.

* To automatically rez a prop when selecting a pose set simply add an additional [PROP](https://github.com/HowardBaxton/nPose/wiki/NC-Contents#prop) line in the same notecard as the [SET](https://github.com/HowardBaxton/nPose/wiki/Menu-System#set) and omit the optional "explicit" parameter in that PROP line.
Now this prop will rez when the pose set is selected from the menu and die when the pose set is changed.

* To manually rez a prop, create a [BTN](https://github.com/HowardBaxton/nPose/wiki/Menu-System#btn) type notecard which contains the [PROP](https://github.com/HowardBaxton/nPose/wiki/NC-Contents#prop) line and omit the optional "explicit" parameter in that PROP line.
Now the prop will be rezzed on demand from a menu button click and die when the pose set is changed.

Normal props (like all props) will automatically dies if the parent (rezzing) build no longer exists in the same region.
