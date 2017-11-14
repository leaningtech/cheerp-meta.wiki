This tutorial will guide you through the steps to create a simple game of pong in C++, and compile it to a combination of WebAssembly (game logic) and JavaScript (game graphics) with Cheerp 2.0.

# Hello World
Source code: [pong.cpp](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong1/pong1.cpp). Link to the example: [link](https://leaningtech.com/cheerp/examples/pong1/pong.html).

We will start by building a simple console-based Hello World. To get started, you need to download Cheerp and [install](https://github.com/leaningtech/cheerp-meta/wiki#buildinstallation) it on your machine. In this tutorial, we will assume a Linux installation of Cheerp available on ``/opt/cheerp/bin/clang++``.

Let's create a new C++ file ``pong.cpp`` as follows:

```C++
#include <cheerp/clientlib.h>
#include <cheerp/client.h>

[[cheerp::genericjs]] void domOutput(const char* str)
{
    	client::console.log(str);
}

void webMain()
{
    	domOutput("Hello World");
}
```

To compile this file to WebAssembly, this simple command will suffice:

```Shell
/opt/cheerp/bin/clang++ -target cheerp -cheerp-mode=wasm -cheerp-wasm-loader=pong.js -O2 -o pong.wasm pong.cpp
```

This command will generate two files: a JavaScript loader (``pong.js``) and a WebAssembly binary (``pong.wasm``). We will need both files to run the application on a browser. When using Cheerp in mixed-output mode, the JavaScript output will also include all the JavaScript output code, which will be normally used to interact with the DOM or any external JavaScript library.

All we need to run this Hello World is a simple HTML page:

```HTML
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>Cheerp test</title>
  </head>
  <body>
    <canvas id=”pongcanvas”></canvas>
    <script src="pong.js"></script>
  </body>
</html>
```

We only need to reference the JavaScript loader, and the WebAssembly binary will be automatically loaded.

You should see something like this:

<img src="https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong1/pong1.png" width="400px">

# Hello World (Canvas)
<img src="https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong2/pong2.png" width="400px">

[source](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong2/pong2.cpp)

[link](leaningtech.com/cheerp/examples/pong2/pong.html)

```C++
#include <cheerp/clientlib.h>
#include <cheerp/client.h>

// All the graphics code should stay on the JS side. It is possible to tag whole classes with the [[cheerp::genericjs]] tag.
// All members and methods of this class will be compiled to standard JavaScript.
class [[cheerp::genericjs]] Graphics
{
private:
	// When compiling to standard JavaScript it is possible to use DOM objects like any other C++ object.
    	static client::HTMLCanvasElement* canvas;
    	static client::CanvasRenderingContext2D* canvasCtx;
    	static int width;
    	static int height;
public:
	// These methods are here to provide access to DOM and Canvas APIs to code compiled to WebAssembly
    	static void initializeCanvas(int w, int h)
    	{
            	width = w;
            	height = h;
            	canvas = (client::HTMLCanvasElement*)client::document.getElementById("pongcanvas");
            	canvas->set_width(w);
            	canvas->set_height(h);
            	client::document.get_body()->appendChild(canvas);
            	canvasCtx = (client::CanvasRenderingContext2D*)canvas->getContext("2d");
    	}
    	static void debugOutput(const char* str)
    	{
            	canvasCtx->set_font("24px sans-serif");
            	canvasCtx->fillText(str, 0, height - 24);
    	}
};

// This code execute in wasm, and will automatically call the code in the graphics class which is compiled to JS
void webMain()
{
    	Graphics::initializeCanvas(400, 400);
    	Graphics::debugOutput("Hello Canvas");
}
```


# Drawing on the Canvas
<img src="https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong3/pong3.png" width="400px">

[source](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong3/pong3.cpp)

[link](leaningtech.com/cheerp/examples/pong3/pong.html)

```C++
class Platform
{
private:
    	int x;
    	int h;
    	int width;
    	int height;
public:
    	Platform(int x, int y, int width, int height):x(x),y(y),width(width),height(height)
    	{
    	}
    	int getX() const
    	{
            	return x;
    	}
    	int getY() const
    	{
            	return y;
    	}
    	int getWidth() const
    	{
            	return width;
    	}
    	int getHeight() const
    	{
            	return width;
    	}
    	void render() const
    	{
            	Graphics::drawRect(w, y, width, height, 0xffffff);
    	}                                 	 
};
```

```C++
    	static void drawRect(int w, int y, int width, int height, int rgb)
    	{
            	int r = rgb&0xff;
            	int g = (rgb>>8)&0xff;
            	int b = (rgb>>16)&0xff;
            	canvasCtx->set_fillStyle(client::String("").concat("rgb("r, ",", g, ",", b, ")"));
            	canvasCtx->fillRect(x, y, width, height);
    	}
```


# Animation and Keyboard events
<img src="https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong4/pong4.gif" width="400px">

[source](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong4/pong4.cpp)

[link](leaningtech.com/cheerp/examples/pong4/pong.html)

```C++
    	void moveLeft()
    	{
            	x -= 3;
    	}
    	void moveRight()
    	{
            	x += 3;
    	}

```

```C++
void Graphics::keyDownHandler(client::KeyboardEvent* e)
{
    	if(e->get_keyCode() == 37)
            	platform.moveLeft();
    	else
            	platform.moveRight();
}
```

# Final steps
<img src="https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong5/pong5.gif" width="400px">

[source](https://raw.githubusercontent.com/wiki/leaningtech/cheerp-meta/tutorials/tutorial_1/pong5/pong5.cpp)

[link](leaningtech.com/cheerp/examples/pong5/pong.html)

```C++
class Ball
{
private:
    	int x;
    	int y;
    	int vx;
    	int vy;
public:
    	Ball(int x, int y, int vx, int vy):x(x),y(y),vx(vx),vy(vy)
    	{
    	}
    	void update()
    	{
            	x += vx;
            	y += vy;
    	}
    	// Returns true if the ball gets out of the field
    	bool collide(const Platform& platform, int maxX, int maxY)
    	{
            	// If we collided with the bottom side, we lost
            	if(y >= maxY)
                    	return true;
            	// Check left and right side collisions
            	if(x <= 0 || x >= maxX)
                    	vx = -vx;
            	// Check top side collision
            	if(y <= 0)
                    	vy = -vy;
            	// Check collision with the top side of the plaform
            	if(platform.getX() < x && (platform.getX() + platform.getWidth()) > x &&
                    	platform.getY() < y && (platform.getY() + platform.getHeight()) > y)
            	{
                    	vy = -vy;
            	}
            	return false;
    	}
    	void render()
    	{
            	Graphics::drawCircle(x, y, 5, 0xffffff);
    	}
};
```

```C++
void mainLoop()
{  	 
    	// Reset the background to black
    	Graphics::drawRect(0, 0, 400, 400, 0);
    	// Draw the platform
    	platform.render();
    	// Update the ball state
    	ball.update();
    	// Check for collisions
    	bool hasLost = ball.collide(platform, 400, 400);
    	if(hasLost)
            	Graphics::debugOutput("You lost!");
    	// Render the ball
    	ball.render();
}
```

