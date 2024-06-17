Fall provides the following extension types.

| Extension type | Description                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------- |
| Source         | Source is responsible to return a `ReadableStream` of items that produce items asynchronously                  |
| Projector      | Projector is responsible to project (modify, annotate, filter, sort, etc.) items with the query from the query component                              |
| Renderer       | Renderer is responsible to produce rendered items from visible items for the select component                  |
| Previewer      | Previewer is responsible to produce a preview content of the cursor item for the preview component             |
| Action         | Action is responsible to perform operations on the cursor, selected, or projected items                        |

# Data flow

All extensions above are involved in Picker's data flow as below.

```mermaid
flowchart TB
Source([Source])
Cmdline[/Cmdline/]
Stream["Source.stream(cmdline)"]
Source --> Stream
Cmdline --> Stream
ReadableStream[/ReadableStream/]
Stream --> ReadableStream
ReadableStream --> ItemCollector
CollectedItems[/CollectedItems/]
ItemCollector -.->|Async| CollectedItems
Projector([Projector])
Projector --> ItemProjector
CollectedItems --> ItemProjector
QueryComponent>QueryComponent]
Query[/Query/]
QueryComponent --> Query
Query --> ItemProjector
ItemProjector -.->|Async| ProjectedItems
Renderer([Renderer])
Renderer --> ItemRenderer
ProjectedItems --> ItemRenderer
RenderedItems[/RenderedItems/]
ItemRenderer -->|Only visible items| RenderedItems
SelectComponent>SelectComponent]
RenderedItems --> SelectComponent
CursorItem[/CursorItem/]
SelectedItems[/SelectedItems/]
SelectComponent -->|Single select| CursorItem
CursorItem --> ItemPreviewer
PreviewItem[/PreviewItem/]
ItemPreviewer --> PreviewItem
PreviewComponent>PreviewComponent]
PreviewItem --> PreviewComponent
Action([Action])
CursorItem --> Action
SelectComponent -->|Multiple select| SelectedItems
SelectedItems --> Action
ProjectedItems --> Action
Action --> Operate
```