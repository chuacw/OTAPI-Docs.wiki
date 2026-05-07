## Description

## Hierarchy
Up to Parent: [IInterface](IInterface)

## Methods
| Method | Description |
| ------------- | ------------- |

## Properties
| Property | Description |
| ------------- | ------------- |
There are no properties.

## Example
```
...
  FMessageGroup: IOTAMessageGroup;
...

var
  MsgSvcs: IOTAMessageServices;
...
  if not Assigned(FMessageGroup) then
    Exit;
  MsgSvcs := BorlandIDEServices as IOTAMessageServices;
  MsgSvcs.AddTitleMessage(AMsg, FMessageGroup);
  MsgSvcs.ShowMessageView(FMessageGroup);
  MsgSvcs.NextMessage(True);
```