- How to run an existing protocol?
- How does it works?
- How to modify an existing protocol?
- Now to write a new protocol?

## How to run an existing protocol?
\todo: add a main() to each protocol

Just create an instance (python object) of the desired protocol, possibly setting some of the protocols parameters, and call the .Run() method of that object. This will create a set of files with the generated evoware scripts, human redeable protocol, and comments, possibly including warnings. It may abort with more or less detailed messages about the errors.

Alternatively run GUI.py to select the protocol, the desired protocol "variant" and change some other minor parameters like number of samples or requeried reagents volume.

To make the actual pippeting in the real robot, open the generated .esc script in evoware. It will alert you that the check summe have not been set, which in this case just flags the fact that this is a newly generated script you have not run yet. Accept to load it in the evoware script editor. Here you will have very good assistance to visualize the details of each step and to do a normal, full TECAN validation of the correctness of the script. 

Use the visual worktable map to correctly setup the labware. Use the detailed comments automatically inserted by RobotEvo in the script or the associated .protocol.txt file to fill the expected initial volume of each reagent.

Run the script as usually.

## How does it works?
## How to modify an existing protocol?
## Now to write a new protocol?