```c#
   public enum WheelMode
    {
        ZoomWithWheel,
        Custom,
        None
    }
```
`WheelMode` is a property of a `Panzoom` control. It controls what action to take when the
user is using the mouse wheel to scroll on a panzoom element.

There are 3 `WheelMode` types.

1. `WheelMode.ZoomWithWheel`

Enables zooming with the mouse wheel.

2. `WheelMode.Custom`

Indicates that there is a custom wheel event that is handling wheel scroll.

3. `WheelMode.None`

Indicates that the panzoom element is not zoom-able via mouse wheel. Default mode.

## Example Usage

### Basic Zoom on Mouse Wheel
```razor
<div class="my-main" style="border-style: solid;">
    <Panzoom WheelMode="WheelMode.ZoomWithWheel">
        <img @ref="@context.ElementReference" src="https://homepages.cae.wisc.edu/~ece533/images/pool.png" alt="image"/>
    </Panzoom>
</div>
```

### Custom Wheel Zoom

The default `WheelMode.ZoomWithWheel` is great for quickly enabling zooming on an element. However, what if you
want to implement custom behaviour? In the following example, zooming is only allowed when the user is holding the `Shift` key.

Steps to implementing a custom scroll listener:
1. Set `WheelMode` of a `<Panzoom>` component to `Custom`
2. Create a Task function (example: `private async Task OnWheel(CustomWheelEventArgs args)`)
3. Set `OnWheel` of a `<Panzoom>` component to the new Task function

```razor
<div class="my-main" style="border-style: solid;">
    <Panzoom @ref="_panzoom" WheelMode="@WheelMode.Custom" OnWheel="@OnWheel">
        <img @ref="@context.ElementReference" src="https://homepages.cae.wisc.edu/~ece533/images/pool.png" alt="image"/>
    </Panzoom>
</div>

@code {

    private Panzoom _panzoom;
        
    private async Task OnWheel(CustomWheelEventArgs args)
    {
        if (!args.ShiftKey)
        {
            return;
        }
        await _panzoom.ZoomWithWheel(args);
    }
}
```
The `_panzoom.ZoomWithWheel(CustomWheelEventArgs args)` function handles zooming via mouse wheel scroll.

See [FocalDemo.razor] for a similar example.

[FocalDemo.razor]: https://github.com/shaigem/BlazorPanzoom/blob/master/src/BlazorPanzoom.Demo/Pages/Demos/FocalDemo.razor
