download latest version<br><br>
1. installation<br><br>
add plugin path to MAYA_PLUG_IN_PATH<br>
ex)<br>
`# using python os module`<br>
`import os`<br>
`os.environ["MAYA_PLUG_IN_PATH"] = os.environ["MAYA_PLUG_IN_PATH"] + ";......../pointDistance/plug-in"`<br><br>
add python command path to PYTHONPATH<br>
ex)<br>
`# using python sys module`<br>
`import sys`<br>
`sys.path.append(";......../pointDistance/python")`<br><br>
2. run command<br>
`import pointDistanceTool`<br>
`pointDistanceTool.Set()`<br>