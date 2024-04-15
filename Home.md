# Memos just for me

## Camera size in world units

In a 2D game with an orthographic camera, it can make sense to calculate the size of the section shown by the camera not in pixels but in meters (world units):

```cs
public static class Extension
{
    public static Vector2 GetOrthographicDimensions(this Camera camera)
    {
        float height = camera.orthographicSize * 2;
        float width = camera.aspect * height;

        return new Vector2(width, height);
    }
}

Vector2 size = Camera.main.GetOrthographicDimensions();
```

It might make more sense to calculate the rectangle (the position is the minimum corner, not the center):

```cs
public static Rect GetOrthographicRect(this Camera camera)
{
    Vector3 bottomLeft = camera.ScreenToWorldPoint(Vector3.zero);
    Vector3 topRight = camera.ScreenToWorldPoint(new Vector3(Screen.width, Screen.height, 0));

    return new Rect(bottomLeft, topRight - bottomLeft);
}
```


