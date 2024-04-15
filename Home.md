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

Alternative:

```cs
public static Vector2 GetOrthographicDimensions2(this Camera camera)
{
    Vector3 bottomLeft = camera.ScreenToWorldPoint(Vector3.zero);
    Vector3 topRight = camera.ScreenToWorldPoint(new Vector3(Screen.width, Screen.height, 0));

    return new Vector2(topRight.x - bottomLeft.x, topRight.y - bottomLeft.y);
}
```


