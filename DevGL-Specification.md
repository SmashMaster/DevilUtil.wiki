The following is an example of how DevGL code should look when it's done:

    Shader vertShader = new Shader("shader.vert", Shader.SHADER_VERTEX);
    Shader fragShader = new Shader("shader.frag", Shader.SHADER_FRAGMENT);

    ShaderProgram shader = new ShaderProgram(vertShader, fragShader);
    //ShaderProgram shader = new ShaderProgram("shader.vert", "shader.frag");

    DevGL.use(shader);
    Uniform color = DevGL.getUniform("u_color");
    DevGL.set(color, 1f, 0f, 0f);

    Attribute pos = DevGL.getAttribute("in_pos");
    DevGL.use(pos);

    //DevGL.setUniform("u_color", 1f, 0f, 0f);

    //Draw a red triangle. Use a STREAM_DRAW buffer.
    DevGL.draw(DevGL.Mesh.RAW);
        DevGL.set(pos, 0.0f, 0.0f); DevGL.vertex();
        DevGL.set(pos, 0.5f, 1.0f); DevGL.vertex();
        DevGL.set(pos, 1.0f, 0.0f); DevGL.vertex();
    DevGL.end();

    //Make a red triangle, but don't draw it yet. Use a STATIC_DRAW buffer.
    Mesh mesh = DevGL.define(DevGL.Mesh.RAW);
        DevGL.set(pos, 0.0f, 0.0f); DevGL.vertex();
        DevGL.set(pos, 0.5f, 1.0f); DevGL.vertex();
        DevGL.set(pos, 1.0f, 0.0f); DevGL.vertex();
    DevGL.end();

    //Okay, now draw it.
    DevGL.draw(mesh);

    //Make a red triangle, this time with indices.
    mesh = DevGL.define(DevGL.Mesh.INDEXED);
        DevGL.set(pos, 0.0f, 0.0f); int v0 = DevGL.vertex();
        DevGL.set(pos, 0.5f, 1.0f); int v1 = DevGL.vertex();
        DevGL.set(pos, 1.0f, 0.0f); int v2 = DevGL.vertex();

        DevGL.index(v0);
        DevGL.index(v1);
        DevGL.index(v2);
    DevGL.end();

    //Now draw it.
    DevGL.draw(mesh);