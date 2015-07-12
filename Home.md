Welcome to the pointDistance wiki!

download latest version

1. installation

add plugin path to MAYA_PLUG_IN_PATH

ex) 
`# using python os module`
`import os`
`os.environ["MAYA_PLUG_IN_PATH"] = os.environ["MAYA_PLUG_IN_PATH"] + ";......../pointDistance/plug-in"`

add python command path to PYTHONPATH

ex)
`# using python sys module`
`import sys`
`sys.path.append(";......../pointDistance/python")`

2. run command

import pointDistanceTool
pointDistanceTool.Set()

