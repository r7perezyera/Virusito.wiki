# The Master Screen superclass (Abstract) (MasterScreen.java)

Represents the behavior ANY screen can and should have.
Implements Screen (from LibGDX)
It is abstract, so its methods should be overridden in its subclasses.

### Contents (all Screen classes will inherit these)
```java
    // Atributos disponibles en todas las clases del proyecto
    public static final float WIDTH = 1280;
    public static final float HEIGHT = 720;
    public final Virusito game;

    // Atributos disponibles solo en las subclases
    // Todas las pantallas tienen una cámara y una view
    protected OrthographicCamera camera;
    protected Viewport view;        // TODO could be renamed to viewport, review w/ team
    
    // Todas las pantallas dibujan algo
    protected SpriteBatch batch;
```