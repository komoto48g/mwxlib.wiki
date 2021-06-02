:construction:
This is an introduction to how to enable Emacs-like two-stroke key in wxPython.

1. Mimic the accelerator table

Suppose `hotkey` is a function that converts the event.KeyCode as "hotkey" string and overwrite event.key like `C-M-S-x`. The modifiers are arranged in the same order as matplotlib, such as ctrl + alt(meta) + shift. (The matplotlib has recently changed the order from version 3.4.x to shift+meta+ctrl, but I'm using the old way here)

The way sample code works is very simple.
The key event is passed to the handler of SSM (single state machine).  If you press (and release) the keys 'a' or 'Control-a', the handler performs the specified actions in the list.
This behavior is a mimic of the accelerator table defined on the panel object.
```
from keys import hotkey
import wx

class SSM(dict):
    def __call__(self, event, *args):
        return [act(*args) for act in self.get(event) or()]

class Panel(wx.Panel):
    def __init__(self, parent):
        wx.Panel.__init__(self, parent)
        
        self.handler = SSM({
                'a pressed' : [ lambda v: print('{} is pressed'.format(v.key)) ],
               'a released' : [ lambda v: print('{} is released'.format(v.key)) ],
              'C-a pressed' : [ lambda v: print('{} is pressed'.format(v.key)) ],
             'C-a released' : [ lambda v: print('{} is released'.format(v.key)) ],
        })
        self.Bind(wx.EVT_KEY_DOWN, self.on_key_press)
        self.Bind(wx.EVT_KEY_UP, self.on_key_release)
    
    def on_key_press(self, evt):
        self.handler('{} pressed'.format(hotkey(evt)), evt)
    
    def on_key_release(self, evt):
        self.handler('{} released'.format(hotkey(evt)), evt)

if __name__ == "__main__":
    app = wx.App()
    frm = wx.Frame(None)
    frm.panel = Panel(frm)
    frm.Show()
    app.MainLoop()
```

2. Improve the handler

The next idea is to extend SSM to FSM (Finite state machine).

