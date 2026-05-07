## Description
INTACodeEditorServices allows the user to perform various operations to the Editor as well as obtain information about the editor.

This interface lets you:
*  Register for editor events, including mouse, scrolling, resizing, and painting
(see [INTACodeEditorEvents](INTACodeEditorEvents) below).
*  Look up the view for an editor control and the editor control for a view.
Remember that there is a single buffer but multiple views of that buffer, and
each editor control uses one view.
*  List all editor controls and all edit views.
*  Getting the top editor control (the most recently interacted with).
*  Query if a specific TWinControl is an editor. We do not publish the
TEditControl class, an internal VCL control, so editors are  exposed solely as TWinControls.
*  Get the editor state for an editor control. See more on the editor state below.
You can get the line state from the editor state for any line (you can also get
both in the paint context).
*  Get some miscellaneous information about the editor.
*  Reserve a portion of the editor gutter for your plugin’s use (more below).
*  Invalidate, i.e., cause a repaint, for parts of an editor: by logical line, for a rectangle, or the whole editor. Use this with caution. Repainting is expensive. Usually, the editor caches lines and repaints only lines that are newly scrolled into view or when the active line changes. Be very cautious, causing more
painting than you really need to can lead to performance issues.

Up to Parent: [INTACodeEditorServices280](INTACodeEditorServices280)

## Methods
| Method | Description |
| ------------- | ------------- |

## Properties
| Property | Description |
| ------------- | ------------- |
There are no properties.

