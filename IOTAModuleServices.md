## Description
Provides access to open files. 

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
FModSvcs: IOTAModuleServices;
...

  if not Assigned(FModSvcs) then
    FModSvcs := BorlandIDEServices as IOTAModuleServices;
  var LModule := FModSvcs.FindModule(AFileName);
```