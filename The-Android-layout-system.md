# Overview

The Android layout system works by flagging a View as changed when adjusting certain properties (like a background drawable and text). The flagged state of a view can be checked with the isLayoutRequested function. Flagged views will do their layout in the next run loop. The forceLayout function can be called to do the layout immediately, which ignores the flagged state.

A combination of the isLayoutRequested and forceLayout functions can be used to have an optimized way of forcing a layout pass without waiting for the next run loop.

## Flagging views

* Calling requestLayout will flag the view for layout including all of its parents recursively
* Todo: list other properties flagging a view for layout

## The layout process

When one of the views is flagged, the topmost parent will start with the layout on the next run loop or when forceLayout is called. The layout contains 2 phases, measuring (onMeasure) and positioning (onLayout). To help with the layout process, each view contains a set of layout parameters which will determine how they will be measured or positioned (depending on which class does the layout).

The measure phase will determine the size of each child view. The measure phase is recursive, if a child view contains children, they will be measured as well. It's possible that a view is measured multiple times. For example, if there is a container having 3 text views which want to take the full container width. The first pass determines the minimum width of the container by taking the width of the view with the biggest amount of text. The second pass will size the other text views to take the same width as the largest text view.

The result of the measure phase is stored in the view itself which is pre-allocated for optimization reasons. The measure phase is the biggest part of the layout, the positioning phase will take the previously measured sizes, and use them (in combination with alignment) to set the layout rectangle.

## Measuring views

A view is measured with a view spec and size. The spec determines the meaning of the size and is separate for width and height. The spec can be the following:

* Unspecified: the size is ignored and the view should measure itself as the smallest possible size for display
* At most: the size is used as a limit, it should not be bigger than the given value (even if the view needs it)
* Exact: the view should measure itself exactly as the given size, even if it needs less space. Usually this spec is used during a second pass of the measure phase and only width or height needs to be calculated

## What UniLayout tries to fix

* Support for minimum and maximum sizes is unclear or limited, UniLayout makes the layout container responsible for handling minimum/maximum width and height so they can be used with every type of child view
* There are multiple layout parameter classes for the basic layout containers, for UniLayout containers only one is needed