## Description
IOTASourceEditor is an editor interface for source files and represents a single source file. Cast an [IOTAEditor](IOTAEditor) to IOTASourceEditor using the [Supports](http://docwiki.embarcadero.com/Libraries/en/System.SysUtils.Supports) function, or the [as](http://docwiki.embarcadero.com/RADStudio/en/Class_References#The_as_Operator) keyword.


## Hierarchy
Up to Parent: [IOTASourceEditor180](IOTASourceEditor180)

## Methods
| Method | Description |
| ------------- | ------------- |
| SwitchToView | Switches the editor to the specified view by view index. The AViewContext parameter is passed along to the specified view which can be used to indicate any view-specific context or selection criteria. |
| SwitchToView | Switches the editor to the specified view by view identifier. The AViewContext parameter is passed along to the specified view which can be used to indicate any view-specific context or selection criteria. |

## Properties
There are no properties.

## Example
The following example extracts an IOTASourceEditor from an IOTAModule.
```
function GetSourceEditor(const AModule: IOTAModule): IOTASourceEditor;
var
  I: Integer;
  Editor: IOTAEditor;
begin
  Result := nil;
  for I := 0 to AModule.GetModuleFileCount - 1 do
  begin
    Editor := AModule.GetModuleFileEditor(I);
    if Supports(Editor, IOTASourceEditor, Result) then
      Exit;
  end;
end;
```
