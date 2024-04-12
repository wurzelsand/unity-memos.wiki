# Notification when window size changes

* Create empty game object **ScreenDetector**.
* Add script **ScreenDetector.cs** to game object *ScreenDetector*:

```cs
using System;
using UnityEngine;

public class ScreenDetector : MonoBehaviour
{
    public static event Action<Vector2> OnScreenSizeChanged;

    protected void OnRectTransformDimensionsChange()
    {
        OnScreenSizeChanged?.Invoke(new Vector2(Screen.width, Screen.height));
    }
}
```

* In game object *ScreenDetector* add component *Canvas* and set
    * *Render Mode*: *Screen Space - Overlay*

* If you want to be notified about dimension changes in any game object:

```cs
using UnityEngine;

public class MyGameObject : MonoBehaviour
{
    private void Awake()
    {
        ScreenDetector.OnScreenSizeChanged += OnDimensionsChanged;
    }

    private void OnDimensionsChanged(Vector2 dimensions)
    {
        Debug.Log($"{dimensions.x} x {dimensions.y}");
    }
}
```