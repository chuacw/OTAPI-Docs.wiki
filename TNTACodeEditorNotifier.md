## Description
Descend from this class, and override any/all of the following virtual methods in order to respond to editor events and perform custom drawing:

* function AllowedEvents: TCodeEditorEvents; 
* function AllowedGutterStages: TPaintGutterStages;
* function AllowedLineStages: TPaintLineStages;
* function UIOptions: TCodeEditorUIOptions; 

Then attach events to any/all of these following properties:

* property OnEditorScrolled: TEditorScrolledEvent read FEditorScrolled write FEditorScrolled;
* property OnEditorResized: TEditorResizedEvent read FEditorResized write FEditorResized;
* property OnEditorElided: TEditorElidedEvent read FEditorElided write FEditorElided;
* property OnEditorUnElided: TEditorElidedEvent read FEditorUnElided write FEditorUnElided;
* property OnEditorMouseDown: TEditorMouseDownEvent read FEditorMouseDown write FEditorMouseDown;
* property OnEditorMouseUp: TEditorMouseUpEvent read FEditorMouseUp write FEditorMouseUp;
* property OnEditorMouseMove: TEditorMouseMoveEvent read FEditorMouseMove write FEditorMouseMove;
* property OnEditorBeginPaint: TEditorBeginPaintEvent read FEditorBeginPaint write FEditorBeginPaint;
* property OnEditorEndPaint: TEditorEndPaintEvent read FEditorEndPaint write FEditorEndPaint;
* property OnEditorPaintGutter: TEditorPaintGutterEvent read FEditorPaintGutter write FEditorPaintGutter;
* property OnEditorPaintLine: TEditorPaintLineEvent read FEditorPaintLine write FEditorPaintLine;
* property OnEditorPaintText: TEditorPaintTextEvent read FEditorPaintText write FEditorPaintText;

## Hierarchy
Up to Parent: [TNotifierObject](TNotifierObject)

## Implemented interfaces
[INTACodeEditorEvents](INTACodeEditorEvents)

## Methods
| Method | Description |
| ------------- | ------------- |
| AllowedEvents: TCodeEditorEvents |
| AllowedGutterStages: TPaintGutterStages |
| AllowedLineStages: TPaintLineStages |
| UIOptions: TCodeEditorUIOptions |

## Properties
| Property | Description |
| ------------- | ------------- |
| OnEditorScrolled: TEditorScrolledEvent read FEditorScrolled write FEditorScrolled |
| OnEditorResized: TEditorResizedEvent read FEditorResized write FEditorResized; |
| OnEditorElided: TEditorElidedEvent read FEditorElided write FEditorElided; |
| OnEditorUnElided: TEditorElidedEvent read FEditorUnElided write FEditorUnElided; |
| OnEditorMouseDown: TEditorMouseDownEvent read FEditorMouseDown write FEditorMouseDown; |
| OnEditorMouseUp: TEditorMouseUpEvent read FEditorMouseUp write FEditorMouseUp; |
| OnEditorMouseMove: TEditorMouseMoveEvent read FEditorMouseMove write FEditorMouseMove; |
| OnEditorBeginPaint: TEditorBeginPaintEvent read FEditorBeginPaint write FEditorBeginPaint; |
| OnEditorEndPaint: TEditorEndPaintEvent read FEditorEndPaint write FEditorEndPaint; |
| OnEditorPaintGutter: TEditorPaintGutterEvent read FEditorPaintGutter write FEditorPaintGutter; |
| OnEditorPaintLine: TEditorPaintLineEvent read FEditorPaintLine write FEditorPaintLine; |
| OnEditorPaintText: TEditorPaintTextEvent read FEditorPaintText write FEditorPaintText; |
