Since it often happens that you want to use different custom uniforms in shaders, it is now possible to pass custom parameters to shader uniforms using the render device. The following example shows how this can be done. 

### Baseline values

**Please note that GFX automatically passes the following standard attribute pointers and uniforms to the shader:**

**AttributePointer:**

- layout(location = 0) in vec3 inPosition;
- layout(location = 1) in vec2 inTexCoord;
- layout(location = 2) in vec3 inNormal; 
- layout(location = 3) in vec4 inTangents;

**Uniforms:**

- uniform mat4 p_mat;
- uniform mat4 v_mat;
- uniform mat4 m_mat;
- uniform vec4 vertexColor;
- uniform sampler2D textureSampler;

### Custom Shader

Coming to the custom shader, I created a simple specular shader. It has the basic attributes and uniforms described above and also has uniforms for the light in the scene.

**Vertex Shader**
```glsl
#version 330 core

layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec2 inTexCoord;
layout(location = 2) in vec3 inNormal;

out vec3 position;
out vec3 normal;
out vec2 texCoord;

uniform mat4 p_mat;
uniform mat4 v_mat;
uniform mat4 m_mat;

void main() {
    mat4 mvp = p_mat*v_mat*m_mat;
    position = vec3(m_mat*vec4(inPosition, 1.0));
    normal = transpose(inverse(mat3(m_mat)))*inNormal;
    texCoord = inTexCoord;
    gl_Position = mvp*vec4(inPosition, 1.0);
}
``` 

**Fragment Shader**
```glsl
#version 330 core

in vec3 position;
in vec3 normal;
in vec2 texCoord;

out vec4 fragColor;
uniform sampler2D textureSampler;
uniform vec3 lightPos;
uniform float lightIntensity;
uniform vec3 lightColor;
uniform vec3 viewPos;

void main() {
    vec3 color = texture(textureSampler, texCoord).rgb;
    vec3 n_normal = normalize(normal);

    vec3 ambient = lightIntensity*lightColor;
    vec3 lightDir = normalize(lightPos-position);

    float diff = max(dot(lightDir, n_normal), 0.0);
    vec3 diffuse = diff*lightColor;

    vec3 viewDir = normalize(viewPos-position);

    float spec = 0.0;
    vec3 halfwayDir = normalize(lightDir+viewDir);
    spec = pow(max(dot(n_normal, halfwayDir), 0.0), 64.0);
    vec3 specular = spec*lightColor;

    vec3 result = (ambient + diffuse + specular) * color;

    fragColor = vec4(result, 1.0);
}
```

As you can see, this shader has the following uniforms: `lightPos`, `lightColor`, `lightIntensity`, `viewPos`. We will now set these in our Rust code.

```rust

// Create a struct for our light
pub struct Light {
    light_color : Vector3<f32>,
    light_pos : Vector3<f32>,
    light_intensity : f32
}

fn main() {
    // Create the game window with a width of 800px and height of 600px
    let mut window = Window::new(800, 600, "My Game", true);

    // Create the 3D camera with position, look-at direction, and other parameters
    let mut camera = PerspectiveCamera::new(
        Vector3::new(0.0, 0.25, 0.0), // Camera look-at direction
        Vector3::new(0.0, 0.0, 0.0), // Camera look-at direction
        Vector3::new(1920.0, 1080.0, 0.0), // Camera viewport size (width, height)
        0.1, // Near clipping plane
        50.0, // Far clipping plane
        70.0, // Field of view (FOV) in degrees
    );

    // Create the screen shader program
    let mut screen_shader = ScreenShader::build_shader_program();
    window.render_device.build_shader_program(&mut screen_shader);

    // Create the mesh shader program for rendering 3D models
    let mut mesh_shader = MeshShader::build_shader_program();
    window.render_device.build_shader_program(&mut mesh_shader);

    // Create an custom shader
    let mut custom_shader = ShaderProgram::PreBuild { 
        fragment_shader: Shader::default(),
        vertex_shader: Shader::default() 
    };
    custom_shader.load_fragment_shader(String::from("C:/Users/andy1/Documents/RustProjects/game2/src/shader/f_specular.glsl"));
    custom_shader.load_vertex_shader(String::from("C:/Users/andy1/Documents/RustProjects/game2/src/shader/v_specular.glsl"));
    window.render_device.build_shader_program(&mut custom_shader);

    // Create a render target to render the 3D scene onto (texture to be displayed)
    let mut render_target = window.render_device.create_render_target(800, 600);

    // Create a 3D transformation for mesh positioning, rotation, and scaling
    let mut transform = Transform3D::new(Vector3::new(0.0, 0.0, -1.0), Vector3::new(0.0, 0.0, 0.0), Vector3::new(1.0, 1.0, 1.0));

    // Load a 3D model in GLTF format
    let mut meshesh = AssetLoader::load_gltf("D:/3D Modele/GFX-Lib/Test2/untitled.gltf");

    // Initialize the meshes in the scene
    for mesh in &mut meshesh {
        window.render_device.init_mesh(mesh);
    }

    // Create an light
    let light = Light{
        light_color: Vector3::new(1.0, 1.0, 1.0),
        light_pos: Vector3::new(5.0, 15.0, 5.0),
        light_intensity: 0.3
    };

    let mut ellapsed_time = Instant::now();

    // Game loop, runs until the window is closed
    while !window.should_close() {
        window.poll_events();

        // Move the camera when the 'S' or 'W' keys are pressed
        if window.key_down(Key::S) {
            camera.translate_xyz(0.0, 0.0, -0.05);
        }
        else if window.key_down(Key::W) {
            camera.translate_xyz(0.0, 0.0, 0.05);
        }

        // Rotate the transform around the X and Y axes
        // transform.turn_xy(0.0, 1.0);

        // Get the current viewport size (for resizing)
        let viewport = window.get_viewport();

        // Set the render viewport (area of the window where we render)
        window.render_device.set_viewport(viewport);

        // Set the camera for rendering (so the scene is rendered from the correct perspective)
        window.render_device.set_camera(&mut camera);

        // Render to a texture (off-screen rendering)
        window.render_device.resize_render_target(&mut render_target, viewport.size.x, viewport.size.y);
        window.render_device.bind_render_target(render_target); // Bind the render target
        window.render_device.clear_color(Vector4::new(0.07, 0.0, 0.05, 0.0)); // Set the clear color for the render target
        window.render_device.clear();

        window.render_device.bind_shader_program(&mut custom_shader); // Bind the mesh shader and set the custom uniforms
        window.render_device.prepare_shader_3f("lightPos", light.light_pos.x, light.light_pos.y, light.light_pos.z);
        window.render_device.prepare_shader_3f("lightColor", light.light_color.x, light.light_color.y, light.light_color.z);
        window.render_device.prepare_shader_1f("lightIntensity", light.light_intensity);
        window.render_device.prepare_shader_3f("viewPos", camera.position.x, camera.position.y, camera.position.z);

        for mesh in &mut meshesh {
            window.render_device.draw_mesh(&mut transform, mesh, true); // Draw each mesh with the current transformation
        }
        window.render_device.unbind_shader_program(); // Unbind the shader program
        window.render_device.unbind_render_target(); // Unbind the render target

        // Render the texture to the screen (now it becomes visible on the window)
        window.render_device.clear_color(Vector4::new(0.07, 0.0, 0.05, 1.0)); // Set the screen clear color
        window.render_device.clear(); // Clear the screen
        window.render_device.bind_shader_program(&mut screen_shader); // Bind the screen shader program
        window.render_device.draw_render_target(render_target); // Draw the render target (texture) to the screen
        window.render_device.unbind_shader_program(); // Unbind the screen shader

        // Swap the buffers (to show the new frame)
        window.swap_buffers();

        // Calculate and display frame time.
        let ellapsed = ellapsed_time.elapsed().as_millis();
        ellapsed_time = Instant::now();
        println!("Rendered frame within {} ms. With error {}", ellapsed, window.render_device.get_error());
    }
    // Dispose of resources when done (cleanup)
    window.render_device.dispose_shader_program(&mut mesh_shader);
    window.render_device.dispose_shader_program(&mut screen_shader);
    window.render_device.dispose_shader_program(&mut custom_shader);
    for mesh in &mut meshesh {
        window.render_device.dispose_mesh(mesh, true);
    }
    window.render_device.dispose_render_target(&mut render_target);
    window.render_device.dispose(); // Dispose of the window and device resources
}
```

