To make a game with DevilUtil, you must have LWJGL and DevilUtil included in your project. See 'how to 

Making a game with DevilUtil is as simple as extending the Game class. Here is a full example of a working window:

    import com.samrj.devil.config.*;
    import com.samrj.devil.display.DisplayException;
    import com.samrj.devil.display.HintSet;
    import com.samrj.devil.game.Game;
    import org.lwjgl.glfw.GLFW;
    import org.lwjgl.glfw.GLFWErrorCallback;

    public class Main extends Game
    {
        //Context and window hints.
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

The configuration simply maps named fields to values. You can register as many fields as you want. The following 5 fields will affect DevilUtil game creation:

* **fullscreen** - Whether to create a full-screen window.
* **borderless** - Whether the window should be decorated or not. Does nothing to full-screen windows. You may create a borderless fullscreen window by setting this to true, `fullscreen` to false, and `res` to your desktop resolution.
* **res** - The desired resolution, in pixels.
* **vsync** - Whether to use vertical synchronization. Prevents screen tearing at the expense of frame rate.
* **fps** - What frame rate to run at, in frames per second. Overridden by `vsync`.


You may also load configurations from text files with the following format:

    fullscreen: false //Comments are allowed
    borderless: false
    res: 1280, 720
    vsync: false
    fps: 60

Continuing onward, make sure to override the default constructor to pass in your hints and configuration, and to run any initialization code for your game.

        private Main()
        {
            super("Game", hints(), config());

            //Set up your game here.
        }

        //These input methods are called in the order they were recieved, at the
        //beginning of each frame.

        @Override
        public void onMouseMoved(float x, float y, float dx, float dy) {}

        @Override
        public void onMouseButton(int button, int action, int mods) {}

        @Override
        public void onMouseScroll(float dx, float dy) {}

        @Override
        public void onKey(int key, int action, int mods) {}

        @Override
        public void step(float dt)
        {
            //Called after the input methods and before rendering. May be called any
            //number of times per frame, depending on the frame rate. The time step
            //is not constant, but is guaranteed not to be much larger or smaller
            //than 1/120th of a second.
        }

        @Override
        public void render()
        {
            //Called once per frame, after the time step.
        }

        @Override
        public void onDestroy()
        {
            //Called by destroy();
        }
    }

Finally, simply create an instance of your game and run it:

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