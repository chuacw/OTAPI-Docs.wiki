## Description


function AdjustCompletion(const ACompletion: TOTACodeComp; var AError: Boolean; var AMessage: string): Boolean;
function AdjustDiagnostic(const ADiagnostics: TOTALSPPublishDiagMsg): Boolean;
function AdjustGotoDefinition(const ADefinitionResponse: TOTALSPDefinitionResponse; var AError: Boolean; var AMessage: string): Boolean;
function AdjustHintText(var AId: Integer; var AHintText: string; var AError: Boolean; var AMessage: string; const AHoverResponse: TOTALSPHoverResponse): Boolean;
function AdjustParamCompletion(const ASignatureHelpResult: TOTALSPSignatureResponse; var AError: Boolean; var AMessage: string): Boolean;

## Hierarchy
Up to Parent: [IInterface](IInterface)

## Methods
| Method | Description |
| ------------- | ------------- |
| AdjustCompletion(const ACompletion: TOTACodeComp; var AError: Boolean; var AMessage: string): Boolean; |
| AdjustDiagnostic(const ADiagnostics: TOTALSPPublishDiagMsg): Boolean; |
| AdjustGotoDefinition(const ADefinitionResponse: TOTALSPDefinitionResponse; var AError: Boolean; var AMessage: string): Boolean; |
| AdjustHintText(var AId: Integer; var AHintText: string; var AError: Boolean; var AMessage: string; const AHoverResponse: TOTALSPHoverResponse): Boolean; |
| AdjustParamCompletion(const ASignatureHelpResult: TOTALSPSignatureResponse; var AError: Boolean; var AMessage: string): Boolean; |

## Properties
| Property | Description |
| ------------- | ------------- |
There are no properties.
