## Description
Use the IOTAEditReader class to gain read access to an editor buffer:

    NOTES:
     o The buffer is accessed as a linear "file" with line breaks included.
     o This reader interface could be accessed through a custom read-only
       TStream descendant.
     o "Buffer" will contain UTF8-encoded data if the editor contains Unicode
       characters

    WARNING!!!
     o An IOTAEditReader should never be active at the same time as an IOTAEditWriter.

## Hierarchy
Up to Parent: [IUnknown](IInterface)

## Methods
| Method | Description |
| ------------- | ------------- |
| GetText |  | 

## Properties
There are no properties.

## Example
```
...
  ASourceEditor: IOTASourceEditor; 
  VFileAge: TDateTime;
...
begin
  Result := '';
  var LEditorContent: IOTAEditorContent;
  if Supports(ASourceEditor, IOTAEditorContent, LEditorContent) then
    begin
      var LStatStg: TStatStg;
      var LStream := LEditorContent.GetContent;
      LStream.Stat(LStatStg, STATFLAG_NONAME);
      var LSize := LStatStg.cbSize;
      SetLength(Result, LSize);
      var LReader: IOTAEditReader := ASourceEditor.CreateReader;
      var LPos: Longint := 0;
      LReader.GetText(LPos, @Result[1], LSize);
      VFileAge := LEditorContent.GetContentAge;
    end;
end;
```
