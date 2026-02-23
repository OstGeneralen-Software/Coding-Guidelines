# OstGeneralen Software Code Style

_Clang-format file is available for the code guidelines_

## Overview
What | Prefix | Case | Example
:- | :- | :- | :-
Class/Struct | N/A | `Pascal` | `class ExampleClass`
Interface | `I` | `Pascal` | `class IExampleInterface`
Enum | `E` | `Pascal` | `enum class ESomeEnum`
Function | N/A | `Pascal` | `void FunctionName()`
Argument | `a` | `camel` | `int aArgumentData` 
Member (`private`) | `_` | `camel` | `int _privateMember` 
Member (`public`) | N/A | `camel` | `int publicMember` 

## Formatting
* Tabs are used for indentation (one tab per indentation)
* Spaces should be used within argument lists `( int aArg, int aSecond )`
* `template<>` goes above the type/function it relates to
* All `{` should go on a newline after the `if` or similar keyword they belong to
    * Always use `{` and `}` for if statements even if they are singular
 
* Includes should be ordered alphabetically and ideally be grouped by the library they belong to
    * Include uses `<>` for any headers not part of the current project
    * Include uses `""` for any headers that are part of the current project
 
## Clang-format File
```clang-format
BasedOnStyle: Microsoft
IndentWidth: 4

NamespaceIndentation: All
SpacesInParentheses: Yes

AccessModifierOffset: -4
ColumnLimit: 120

IncludeBlocks: Regroup
SortIncludes: true

IncludeCategories:
  - Regex: '^\"[^\"]*\"$' 
    Priority: 1
    SortPriority: 1

  - Regex: '^<Ost/Common/.*>$' 
    Priority: 2
    SortPriority: 2

  - Regex: '^<Ost/System/.*>$' 
    Priority: 3
    SortPriority: 3

  - Regex: '^<Ost/Graphics/.*>$' 
    Priority: 4
    SortPriority: 4

  - Regex: '<dxgi\.h|d3d11\.h|d3dcompiler\.h>$' 
    Priority: 5
    SortPriority: 5

  - Regex: '<json\.hpp>$' 
    Priority: 6
    SortPriority: 6

  - Regex: '^<[^\/]*>$' 
    Priority: 7
    SortPriority: 7

PointerAlignment: Left
ReferenceAlignment: Left

BreakTemplateDeclarations: Yes
BreakConstructorInitializers: BeforeComma
```
