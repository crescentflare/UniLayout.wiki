# Overview

The iOS layout system works by flagging a UIView as changed when adjusting certain properties (like bounds and text). Flagged views will layout their subviews immediately (when calling layoutIfNeeded), or in the next run loop.

## Flagging views

* When changing the frame or bounds of a UIView, it will flag itself and its parent (but not its parent's parent)
* Calling setNeedsLayout only flags the view itself
* Todo: list other properties flagging a view for layout

## The layout process

When calling layoutIfNeeded, UIKit will run a private function to check the flagged state. If the view is flagged, it will call layoutSubviews and removes the flag afterwards. It will only run layoutSubviews on the view which layoutIfNeeded was called on (if a parent was flagged as well, it will be handled later).

When a run loop starts, all flagged views are collected and sorted from top to bottom (parents first). Then it will call layoutSubviews on all flagged views and finally removes all flags.