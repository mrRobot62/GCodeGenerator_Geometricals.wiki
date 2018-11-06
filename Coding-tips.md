## Using ToolTips

Since version 0.10 it is possible to use tooltips for entry widgets. See below code snippet

<code>
w99 = FloatEntry(self.frmButtonsIndividualContent, width=10, textvariable=self.__safety_Z, mandatory=False)</code><br>
<code>w99.grid(row=row, column=3, sticky=W)</code><br>
<code>ToolTip(w99, text="move Z to this value if finished")</code>
<br><br>
Save object into a variable. Via this variable you can put the widget into your grid and use the reference for your tooltip. You can use more parameters for the ToolTip
<br><br>
<code>def __init__(self, widget, </code><br>
<code>             bg='#FFFFEA', </code><br>
<code>             pad=(5, 3, 5, 3), </code><br>
<code>             text='widget info', </code><br>
<code>             waittime=400, </code><br>
<code>             wraplength=250) </code><br>

#