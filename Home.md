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

## Infinite Parallax Scrolling

Place single sprites on different layers in the world and add this script to them:

```cs
using UnityEngine;

public class ParallaxScrolling : MonoBehaviour
{
    /// <summary>
    /// A maximum value of 1 as the backmost layer. 0 for the player's layer.
    /// Negative values for layers in front of the player.
    /// </summary>
    [SerializeField]
    private float _scrollMultiplier;

    private Camera _camera;
    private SpriteRenderer _spriteRenderer;
    private Vector3 _initialCameraPosition;
    private Vector3 _initialPosition;

    // The scrolled [_initialPosition];
    private Vector3 _anchorPoint;

    private Vector3 _scale;

    // The distance between the left edge of the sprite and its pivot (scaled):
    private float _xOffset;

    // The scaled width:
    private float _actualSpriteWidth;

    // The ratio of [_xOffset] to [_actualSpriteWidth]:
    private float _ratio;

    // The tiling needs some extra width to overlap the cameras right border:
    private float _extraWidth;

    private void Start()
    {
        _camera = Camera.main;
        _initialCameraPosition = _camera.transform.position;
        _initialPosition = transform.position;
        _anchorPoint = _initialPosition;
        _spriteRenderer = gameObject.GetComponent<SpriteRenderer>();

        _scale = transform.localScale;
        _xOffset = -_spriteRenderer.localBounds.min.x * _scale.x;
        _actualSpriteWidth = _spriteRenderer.localBounds.size.x * _scale.x;
        _ratio = _xOffset / _actualSpriteWidth;
        _extraWidth = _camera.GetOrthographicRect().size.x / 20;

        DrawTiles();
    }

    private void Update()
    {
        _anchorPoint.x =
            _initialPosition.x
            + _scrollMultiplier * (_camera.transform.position.x - _initialCameraPosition.x);
        DrawTiles();
    }

    private void DrawTiles()
    {
        Rect cameraRect = _camera.GetOrthographicRect();
        TileSpriteFrom(cameraRect.xMin, cameraRect.xMax);
    }

    private void TileSpriteFrom(float fromLeft, float toRight)
    {
        float anchorsLeftEdge = _anchorPoint.x - _xOffset;

        int countToLeft = Mathf.FloorToInt((fromLeft - anchorsLeftEdge) / _actualSpriteWidth) - 1; // extra -1 to prevent artefacts
        float mostLeftSpritePositionX = _anchorPoint.x + countToLeft * _actualSpriteWidth;
        float mostLeftSpriteLeftEdge = mostLeftSpritePositionX - _xOffset;

        float scaledWidth = toRight - mostLeftSpriteLeftEdge + _extraWidth;
        float unscaledWidth = scaledWidth / _scale.x;
        float unscaledHeight = _spriteRenderer.localBounds.size.y;

        _spriteRenderer.drawMode = SpriteDrawMode.Tiled;
        _spriteRenderer.size = new Vector2(unscaledWidth, unscaledHeight);

        float pivotX = mostLeftSpriteLeftEdge + _ratio * scaledWidth;
        transform.position = new Vector3(pivotX, _anchorPoint.y, _anchorPoint.z);
    }
}
```


