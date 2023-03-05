All UI that is drawn by GTAUI except menus uses the UI component system.

# TLDR
* UI Components can be created by inheriting from `UIComponent`
* Top-level UI components must be registered by calling it's `Register()` method.
* UI components can override / must override various methods:
  * `OnInitialize()` called the first frame the UI component is registered with the `UIController`.
  * `Update()` called every frame the UI component is registered with the `UIController`.
  * `Render()` called every frame the UI component is registered with the `UIController` and its `Visible` property is true.
  * `OnDisposed()` called before the UI component is no longer managed by the `UIController`.
  * `OnKeyDown()` called when the user pressed a key down.
  * `OnKeyUp()` called when the user releases a key.
  * `OnMouseMove()` called when the mouse position has changed compared to the last frame.
  * `OnMouseButtonChanged()` called when the mouse button state has changed compared to the last frame.
  * `OnMouseScroll()` called every frame when the mouse wheel is scrolling.

