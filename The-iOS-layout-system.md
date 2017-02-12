# Overview

The iOS layout system works by flagging a UIView as changed when adjusting certain properties (like bounds and text). Flagged views will layout their subviews immediately (when calling layoutIfNeeded), or in the next run loop.

## Flagging views

* When changing the frame or bounds of a UIView, it will flag itself and its parent (but not its parent's parent)
* Calling setNeedsLayout only flags the view itself
* Todo: list other properties flagging a view for layout

## The layout process

When calling layoutIfNeeded, UIKit will run a private function to check the flagged state. If the view is flagged, it will call layoutSubviews and removes the flag afterwards. It will only run layoutSubviews on the view which layoutIfNeeded was called on (if a parent was flagged as well, it will be handled later).

When a run loop starts, all flagged views are collected and sorted from top to bottom (parents first). Then it will call layoutSubviews on all flagged views and finally removes all flags.

## Measuring views

During layout, views will be measured to determine their position and sizes by AutoLayout (in combination with constraints) and other views like UITableView (to determine the height of a UITableViewCell). Measuring can be done using the following functions:

* intrinsicContentSize: returns a size which matches its content (and doesn't change depending on available height or width), for example the size of an image on a UIImageView. This size can change if the content of the view is updated (for example, a new image is set on an image view)
* sizeThatFits: measures a size depending on available width or height. With the addition of AutoLayout, the function below is the replacement of sizeThatFits
* systemLayoutSizeFitting: measures the view based on a given size with certain constraints. If the given size is zero (or UILayoutFittingCompressedSize), the view should return its smallest possible size (but can still take all the space that it needs). Otherwise, the given size is the limit and the view shouldn't return a bigger size, even if it needs it. The optional parameters are width and height constraint priorities, used in AutoLayout (to control the priority of the size parameter against the constraints on the view itself)

## What UniLayout tries to fix

* When a view changes a property or content affecting layout, only its direct parent is notified. Because there can be multiple parents further up the view tree, the layout will miss some important updates
* There is unclarity on how to correctly measure a view when, for example, the height depends on the given width. The size in systemLayoutSizeFitting can either be a limit or the exact size (in the first case the height could be smaller than in the second case)
* The scroll view has 2 possible subviews to display the scrollbars which can not be identified
* In the table view cells, some margins and icon sizes are unknown (like the chevron icon and the icons used in edit mode)
* It's hard to remove hidden views from the layout system and it depends on the layout whether that's desired or not. An extra variable is needed to specify this behavior