# Replicated Canvas Manager (AInfo)
#include "CanvasHelpers/AReplicatedCanvasManager.h"

## Functions
* Array<CanvasLineData> GetCanvasLines()

## Delegates
* OnLineAdded (BoardName, CanvasLineData)
    - Broadcasted on server and all clients whenever a new line is added to any board.