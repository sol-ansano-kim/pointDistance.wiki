[download latest version(v0.1.3)](https://github.com/sol-ansano-kim/pointDistance/archive/0.1.3.zip)<br><br>
Please change the nodeTypeID in plug-in/pointDistance.py (line 9), this plugin uses ID of some maya example node.

1. installation<br><br>
add plugin path to MAYA_PLUG_IN_PATH<br>
ex)<br>
`# using python os module`<br>
`import os`<br>
`os.environ["MAYA_PLUG_IN_PATH"] = os.environ["MAYA_PLUG_IN_PATH"] + ";< tool installed path >/plug-in"`<br><br>
add python command path to PYTHONPATH<br>
ex)<br>
`# using python sys module`<br>
`import sys`<br>
`sys.path.append("< tool installed path >/python")`<br><br>
2. run command<br>
Select two vertices and run this command<br>
`import pointDistanceTool`<br>
`node_name = pointDistanceTool.Set()`<br>

A pointDistance node will be created, and the node will calculate distance between two vertices as outValue.