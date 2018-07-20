#

### Program flow

#### Run time of protocol creation

 - Select the text (str) name of the protocol class (`Protocol.name` or
 `Executable.name`): manually or by using `RobotEvo\EvoScriPy\GUI.App`

 - Use `protocols.available` or `GUI4Protocols.new_parameters(prot_name, GUI_protocol)`
 (which will be called for you by `GUI.App.protocol_selected()` which also creates
 a new universal frame `GUI_protocol`)
 to select the corresponding protocol class

 - Using that Protocol or Executable class create a corresponding object
 `Executable.Parameter` optionally passing a `GUI_protocol`.
 This will fill the parameter with default values.

 - Change the default values as need or present it for review to the user by creating and launching
 a corresponding `GUI_init_parameters` (selected from dictionary `GUI4Protocols.GUI4parameters`)
 created inside the  passed `GUI_protocol`.
 NOTE: `GUI4Protocols.new_parameters(prot_name, GUI)` will do all this for you.

 - Finally create an object of the selected protocol class passing to it the
 obtained Protocol.Parameter. Done also by: `GUI_protocol.run_selected()`

 - Now protocol.Run(). This will beging the `protocol`, usually by creating the `Robot` and `Worktable`,
 adding `Labwares` and initial `Reactives`. Then it can stop to run a CheckList() which can show
 many reactive parameters to be reviewed by the user. After that it continue to run until finish.

 -