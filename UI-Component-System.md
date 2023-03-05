All UI that is drawn by GTAUI except menus uses the UI component system.

# TLDR
* UI Components can be created by inheriting from `UIComponent`
* The `UIController` manages a list of UI component hierarchies.
* UI Components can infinitely nest by using the `AddChildComponent()` method of the `UIComponent` class.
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
* There are various boolean toggle available like `NeedsGameControlsDisabled` and `NeedsVisibleMouseCursor` which are automatically handled by the `UIController`.

For more information see the api documentation on the `UIComponent` class.

# Displaying a UI component
Displaying a UI component can be done in 2 steps:
1. registering the UI component my calling `UIComponent.Register()` or `UIController.AddComponent()` (both do exactly the same)
2. Calling the `UIComponent.Show()` method or setting the `UIComponent.Visible` property to `true`.

# Top level component VS regular components
When you create a UI component with multiple child components (which in turn can also have multiple child components, and so on...)
You only need to register the component that is the root of the component tree. (the so called top level component)
The `UIController` will make sure that all events and certain method calls will be propagated through the component tree.

# A note about adding and removing components
Calling the `UIController.AddComponent()` and `UIController.removeComponent()` methods is not guaranteed to immediately add or remove the given component. If the `UIController` is actively looping through the components it will wait until the start of the next frame to add and/or remove components. This can cause a situation where when one component removes another, the removed components `Update()` and or `Render()` methods may still be called for 1 frame. To avoid the above situation, consider setting the `Visible` property of the UI component to be removed to `false` to at least prevent it from rendering.
