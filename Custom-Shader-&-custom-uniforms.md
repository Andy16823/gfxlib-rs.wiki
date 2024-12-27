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
- uniform sampler2D normalMapSampler;

### Custom Shader

Coming to the custom shader, I created a simple specular shader. It has the basic attributes and uniforms described above and also has uniforms for the light in the scene.

**Vertex Shader**
```glsl
#version 330 core

layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec2 inTexCoord;
layout(location = 2) in vec3 inNormal;
layout(location = 3) in vec4 inTangent;

out vec3 position;
out vec3 normal;
out vec2 texCoord;
out vec4 tangent;  

uniform mat4 p_mat;
uniform mat4 v_mat;
uniform mat4 m_mat;

void main() {
    mat4 mvp = p_mat*v_mat*m_mat;
    position = vec3(m_mat*vec4(inPosition, 1.0));
    normal = transpose(inverse(mat3(m_mat)))*inNormal;
    texCoord = inTexCoord;
    tangent = inTangent;
    gl_Position = mvp*vec4(inPosition, 1.0);
}
``` 

**Fragment Shader**
```glsl
#version 330 core

in vec3 position;
in vec3 normal;
in vec2 texCoord;
in vec4 tangent;

out vec4 fragColor;
uniform sampler2D textureSampler;
uniform sampler2D normalMapSampler;
uniform vec3 lightPos;
uniform float lightIntensity;
uniform vec3 lightColor;
uniform vec3 viewPos;

void main() {

    // Sample the base color texture
    vec3 color = texture(textureSampler, texCoord).rgb;

    // Reconstruct the TBN matrix (Tangent, Bitangent, Normal)
    vec3 T = normalize(tangent.xyz); // Extract Tangent (vec3 part of tangent)
    vec3 N = normalize(normal); // Use the interpolated normal
    vec3 B = cross(N, T) * tangent.w; // Compute Bitangent and flip if w < 0
    mat3 TBN = mat3(T, B, N);

    // Sample the normal map and transform to world space
    vec3 normalMap = texture(normalMapSampler, texCoord).rgb;
    normalMap = normalMap * 2.0 - 1.0; // Transform from [0,1] to [-1,1]
    vec3 n_normal = normalize(TBN * normalMap);

    // Calculate ambient lighting
    vec3 ambient = lightIntensity*lightColor;

    // Calculate diffuse lighting
    vec3 lightDir = normalize(lightPos-position);
    float diff = max(dot(lightDir, n_normal), 0.0);
    vec3 diffuse = diff*lightColor;

    // Calculate specular lighting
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
// Define a struct to represent the light source with properties like color, position, and intensity
pub struct Light {
    light_color : Vector3<f32>,
    light_pos : Vector3<f32>,
    light_intensity : f32
}

fn main() {
    // Create the game window with specified width (800px) and height (600px)
    let mut window = Window::new(800, 600, "My Game", true);

    // Initialize the 3D camera with a starting position, direction it looks at, viewport size, and clipping planes
    let mut camera = PerspectiveCamera::new(
        Vector3::new(0.0, 0.25, 0.0), // Camera position in 3D space
        Vector3::new(0.0, 0.0, 0.0), // Camera target (the point it looks at)
        Vector3::new(800.0, 600.0, 0.0), // Camera viewport size (width, height)
        0.1, // Near clipping plane distance
        50.0, // Far clipping plane distance
        45.0, // Field of view (FOV) in degrees
    );

    // Build the screen shader program for rendering the final output to the screen
    let mut screen_shader = ScreenShader::build_shader_program();
    window.render_device.build_shader_program(&mut screen_shader);

    // Build the mesh shader program used to render 3D models
    let mut mesh_shader = MeshShader::build_shader_program();
    window.render_device.build_shader_program(&mut mesh_shader);

    // Create a custom shader program by loading fragment and vertex shaders from files
    let mut custom_shader = ShaderProgram::PreBuild { 
        fragment_shader: Shader::default(),
        vertex_shader: Shader::default() 
    };
    custom_shader.load_fragment_shader(String::from("C:/Users/andy1/Documents/RustProjects/game2/src/shader/f_specular.glsl"));
    custom_shader.load_vertex_shader(String::from("C:/Users/andy1/Documents/RustProjects/game2/src/shader/v_specular.glsl"));
    window.render_device.build_shader_program(&mut custom_shader);

    // Create a render target (texture) to render the 3D scene into, later to be displayed on the screen
    let mut render_target = window.render_device.create_render_target(800, 600);

    // Create a transformation object for mesh positioning, rotation, and scaling in the 3D scene
    let mut transform = Transform3D::new(Vector3::new(0.0, 0.0, -1.0), Vector3::new(0.0, 45.0, 0.0), Vector3::new(1.0, 1.0, 1.0));

    // Load a 3D model (GLTF format) from a file to use in the scene
    let mut meshesh = AssetLoader::load_gltf("D:/3D Modele/GFX-Lib/Test2/untitled.gltf");

    // Initialize the loaded meshes, preparing them for rendering
    for mesh in &mut meshesh {
        window.render_device.init_mesh(mesh);
    }

    // Create a light source with specified color, position, and intensity
    let light = Light{
        light_color: Vector3::new(1.0, 1.0, 1.0), // White light
        light_pos: Vector3::new(5.0, -15.0, 5.0), // Position the light in the 3D space
        light_intensity: 0.3 // Light intensity (brightness)
    };

    // Track the elapsed time for frame rendering
    let mut ellapsed_time = Instant::now();

    // Main game loop, runs until the window is closed
    while !window.should_close() {
        window.poll_events();

        // Handle user input to move the camera (W and S keys for forward/backward, PageUp/PageDown for up/down)
        if window.key_down(Key::S) {
            camera.translate_xyz(0.0, 0.0, -0.05);
        }
        else if window.key_down(Key::W) {
            camera.translate_xyz(0.0, 0.0, 0.05);
        }
        else if window.key_down(Key::PageUp) {
            camera.translate_xyz(0.0, 0.05, 0.0);
        }
        else if window.key_down(Key::PageDown) {
            camera.translate_xyz(0.0, -0.05, 0.0);
        }

        // Get the current viewport size, useful for handling window resizing
        let viewport = window.get_viewport();

        // Set the render viewport, determining the area of the window where we will render the scene
        window.render_device.set_viewport(viewport);

        // Set the camera for rendering (so the scene is rendered from the correct perspective)
        window.render_device.set_camera(&mut camera);

        // Perform off-screen rendering to a texture (render target), so we can manipulate it before displaying
        window.render_device.resize_render_target(&mut render_target, viewport.size.x, viewport.size.y);
        window.render_device.bind_render_target(render_target);
        window.render_device.clear_color(Vector4::new(0.07, 0.0, 0.05, 0.0)); 
        window.render_device.clear();

        // Bind the custom shader program and set the uniform values (e.g., light properties, camera position)
        window.render_device.bind_shader_program(&mut custom_shader);
        window.render_device.prepare_shader_3f("lightPos", light.light_pos.x, light.light_pos.y, light.light_pos.z);
        window.render_device.prepare_shader_3f("lightColor", light.light_color.x, light.light_color.y, light.light_color.z);
        window.render_device.prepare_shader_1f("lightIntensity", light.light_intensity);
        window.render_device.prepare_shader_3f("viewPos", camera.position.x, camera.position.y, camera.position.z);

        // Render each mesh in the scene with the current transformation applied (position, rotation, scaling)
        for mesh in &mut meshesh {
            // You could even set own uniform textures
            // if let Some(normal_map) = &mesh.material.normal_map {
            //     window.render_device.bind_image_texture(gfx::graphics::render_device::TextureSlot::Texture1, normal_map.clone());
            //     window.render_device.prepare_shader_1i("normalMapSampler", 1);
            // }
            window.render_device.draw_mesh(&mut transform, mesh, true);
        }
        window.render_device.unbind_shader_program();
        window.render_device.unbind_render_target();

        // Render the texture (which holds the 3D scene) to the screen
        window.render_device.clear_color(Vector4::new(0.07, 0.0, 0.05, 1.0));
        window.render_device.clear();
        window.render_device.bind_shader_program(&mut screen_shader);
        window.render_device.draw_render_target(render_target);
        window.render_device.unbind_shader_program();

        // Swap the buffers to display the rendered frame on the window
        window.swap_buffers();

        // Calculate and display the frame time (in milliseconds)
        let ellapsed = ellapsed_time.elapsed().as_millis();
        ellapsed_time = Instant::now();
        println!("Rendered frame within {} ms. With error {}", ellapsed, window.render_device.get_error());
    }

     // Cleanup: Dispose of resources when done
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

An here you can see the result from the rendering
![Screenshot 2024-12-27 182402](https://github.com/user-attachments/assets/a5fa9dd4-3281-432b-a8f9-6a9a0ae974f4)