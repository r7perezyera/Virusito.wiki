# The Button Class

### Has 2 constructors
 - One in case the button has a "pathOn" path only
 - One in case the button has "pathOn", "pathOff" paths i.e. it is an on/off button.

### Calling the constructor on some other class. An example:
```java
playBoton = new Button("Botones/Play_Bttn.png").getiButton();
```

### Creating button and adding functionality so pressing it takes you to another screen:
```java
playBoton = new Button("Botones/Play_Bttn.png").getiButton();
        playBoton.setPosition(MasterScreen.WIDTH /2-playBoton.getWidth()/2, MasterScreen.HEIGHT /2-playBoton.getHeight()/2);
        menuStage.addActor(playBoton);
        playBoton.addListener(new ClickListener() {
            @Override
            public void clicked(InputEvent event, float x, float y) {
                super.clicked(event, x, y);
                // Responder al evento del boton
                game.setScreen(new Level(game));
```
