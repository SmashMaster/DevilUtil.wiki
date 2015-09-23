To make a game with DevilUtil, you must have DevilUtil and LWJGL included in your project. See  [Getting Started with DevilUtil](https://github.com/SmashMaster/DevilUtil/wiki/Getting-Started-with-DevilUtil). 

When you're set up, making a game with DevilUtil is as simple as extending the Game class. Below, we will step through a full, working example of a game, one piece of code at a time.

    import com.samrj.devil.config.*;
    import com.samrj.devil.display.DisplayException;
    import com.samrj.devil.display.HintSet;
    import com.samrj.devil.game.Game;
    import org.lwjgl.glfw.GLFW;
    import org.lwjgl.glfw.GLFWErrorCallback;

    public class Main extends Game
    {
        private static HintSet hints()
        {
            HintSet hints = new HintSet();
            hints.hint(GLFW.GLFW_DEPTH_BITS, 16);
            hints.hint(GLFW.GLFW_ALPHA_BITS, 0);
            hints.hint(GLFW.GLFW_STENCIL_BITS, 0);
            return hints;
        }

Hints tell GLFW how to create the window and OpenGL context. For more information on GLFW hints, see the [GLFW documentation](http://www.glfw.org/docs/latest/window.html#window_hints). Some hints override the given configuration, like `GLFW_DECORATED`, which overrides `borderless`.

        //Loadable configuration. You can register custom fields if you want. These
        //fields will affect the window and game loop.
        private static Configuration config()
        {
            Configuration config = new Configuration();
            config.addField("fullscreen", new CfgBoolean(false));
            config.addField("borderless", new CfgBoolean(false));
            config.addField("res", new CfgResolution(1280, 720));
            config.addField("vsync", new CfgBoolean(true));
            config.addField("fps", new CfgInteger(60));
            return config;
        }

The configuration simply maps named fields to values, and can be accessed inside your game. You can register your own custom fields, too. The following 5 fields will affect DevilUtil game creation:

* **fullscreen** - Whether to create a full-screen window.
* **borderless** - Whether the window should be decorated or not. Overridden by `fullscreen`. You may create a borderless fullscreen window by setting this to true, `fullscreen` to false, and `res` to your desktop resolution.
* **res** - The desired resolution, in pixels.
* **vsync** - Whether to use vertical synchronization. Prevents screen tearing at the expense of frame rate.
* **fps** - What frame rate to run at, in frames per second. Overridden by `vsync`.

You may also load a configuration from a text file like this:

    fullscreen: false
    borderless: false //Comments are allowed
    res: 1280, 720
    vsync: true
    fps: 60

Continuing onward, make sure to override the default constructor to pass in your hints and configuration, and to run any initialization code for your game.

        private Main()
        {
            super("Game", hints(), config());

            //Set up your game here.
        }

Also make sure to override the input methods. These input methods are called in the order events were received, at the beginning of each frame. By the time `step()` is called, the input buffer is always empty.

        @Override
        public void onMouseMoved(float x, float y, float dx, float dy) {}

        @Override
        public void onMouseButton(int button, int action, int mods) {}

        @Override
        public void onMouseScroll(float dx, float dy) {}

        @Override
        public void onKey(int key, int action, int mods) {}

The step method is special. It is called after the input methods and before rendering. It may be called any number of times per frame, depending on the frame rate. The time step is not constant, but is guaranteed to be around 1/120th of a second. **WARNING:** If this method executes slower than the time step, it will be called more and more until your game grinds to a halt. You might wish to limit the number of times it can be called per frame.

        @Override
        public void step(float dt) {}

The render method is called once per frame, after the time step. It is the last method called before buffers swap and the new frame is displayed. You can have OpenGL draw calls anywhere, even in the input methods, but this is the most appropriate place for them. Conversely, you can do logic code in this method or ignore `step()` entirely if you want.

        @Override
        public void render()
        {
        }

Any native resources you use can be released in the onDestroy() method.

        @Override
        public void onDestroy() {}
    }

To put everything together, simply create an instance of your game and run it:

        public static void main(String[] args)
        {
            //Set up our error callback, in case something goes wrong.
            GLFWErrorCallback errorCallback = GLFW.GLFWErrorCallback(DisplayException::glfwThrow);
            GLFW.glfwSetErrorCallback(errorCallback);

            Game.init();
            try
            {
                Game instance = new Main();
                instance.run();
                instance.destroy();
            }
            finally //Release native resources, no matter what happens.
            {
                Game.terminate();
            }
        }

That's it! You should have a working OpenGL context and window.

To see the full, working code, [visit this Gist](https://gist.github.com/SmashMaster/b4563dd502c38655d923).