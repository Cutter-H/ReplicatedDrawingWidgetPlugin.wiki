# Welcome to the ReplicatedDrawingWidgetPlugin wiki!
Module: ReplicatedDrawingWidgetPlugin (Runtime)


There are several naming conventions in the plugin using "Canvas". This does not mean it uses a canvas widget, but was used due to the widget acting as a drawing canvas. The widget itself is a UUserWidget that is composed of an Overlay for its root and a Border widget with 0 Render Opacity to receive your mouse inputs. 


## Classes
* [Replicated Canvas Widget Base](https://github.com/Cutter-H/ReplicatedDrawingWidgetPlugin/wiki/Replicated-Canvas-Widget-Base) (UUserWidget)
    - This is the main widget of the plugin. You shouldn't have to interact with the other classes in general usage.
* [World Canvas Subsystem](https://github.com/Cutter-H/ReplicatedDrawingWidgetPlugin/wiki/World-Canvas-Subsystem) (UWorldSubsystem)
    - Used for quick interaction between the widget and the manager. This spawns the manager on the server on world load.</details>
* [Replicated Canvas Manager](https://github.com/Cutter-H/ReplicatedDrawingWidgetPlugin/wiki/Replicated-Canvas-Manager) (AInfo)
    - Holds and receives lines created in the widgets.
* [Canvas Player State Helper](https://github.com/Cutter-H/ReplicatedDrawingWidgetPlugin/wiki/Canvas-Player-State-Helper) (UActorComponent)
    - This is spawned on all player states on the server. It's lightweight and allows the widget to send data to the server.

## Enums and Structs
All structs and enums can be included using:

#include "CanvasHelpers/ReplicatedCanvasData.h"

* PenDataFadeType (Enum)
    - <details><summary>No Fade</summary>No fade will be made.</details>
    - <details><summary>Linear</summary>A consistent fade of 1 to 0 will be made.</details>
    - <details><summary>Curve</summary>A fade determined by a curve is made.</details>
* CanvasPenData (Struct)
    - <details><summary>Brush (Not Used)</summary></details>
    - <details><summary>StepSize(Not Used)</summary></details>
    - <details><summary>Tint (Linear Color)</summary>Tint of the line.</details>
    - <details><summary>Size (float)</summary>Size of the line.</details>
    - <details><summary>OpacityFadeType (PenDataFadeType)</summary>Determines how the opacity fades if the board supports fading.</details>
    - <details><summary>OpacityFadeCurve (Curve Float)</summary>A curve that makes the line opacity decrease if the board fades lines. The resulting value will be an absolute value of -1 to 1.</details>
    - <details><summary>SizeFadeType (PenDataFadeType)</summary>Determines how the line shrinks if the board supports fading.</details>
    - <details><summary>SizeFadeCurve (Curve Float)</summary>A curve that makes the line size decrease if the board fades lines. The resulting value will be an absolute value.</details>
* CanvasLineData (Struct)
    - <details><summary>DrawingPlayer (Name)</summary>Player that drew the line.</details>
    - <details><summary>BoardID (integer)</summary>The unique id used to identify boards of the same player.</details>
    - <details><summary>DrawnTime (float)</summary>The game time at which the line was drawn.</details>
    - <details><summary>StartingPoint (Vector 2D)</summary>The starting point of the line.</details>
    - <details><summary>StartingDirection (Vector 2D)</summary>The starting direction the cursor was going when the line was started.</details>
    - <details><summary>StoppingPoint (Vector 2D)</summary>Stopping Point of the line.</details>
    - <details><summary>StoppingDirection (Vector 2D)</summary>The stopping direction the cursor was going when the line was started.</details>
    - <details><summary>PenData (CanvasPenData)</summary>Pen data that is used for drawing the line.</details>
    - <details><summary></summary></details>