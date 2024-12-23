With the introduction of 3D functionality to the GFX library, it is now possible to load 3D models using the AssetLoader. Currently gtlf formats without embedded textures are supported. Use the `load_gltf` function to get an array of meshes which you can then render.

```RUST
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
        45.0, // Field of view (FOV) in degrees
    );

    // Create the screen shader program
    let mut screen_shader = ScreenShader::build_shader_program();
    window.render_device.build_shader_program(&mut screen_shader);

    // Create the mesh shader program for rendering 3D models
    let mut mesh_shader = MeshShader::build_shader_program();
    window.render_device.build_shader_program(&mut mesh_shader);

    // Create a render target to render the 3D scene onto (texture to be displayed)
    let mut render_target = window.render_device.create_render_target(800, 600);

    // Create a 3D transformation for mesh positioning, rotation, and scaling
    let mut transform = Transform3D::new(Vector3::new(0.0, 0.0, -1.0), Vector3::new(0.0, 0.0, 0.0), Vector3::new(1.0, 1.0, 1.0));

    // Load a 3D model in GLTF format
    let mut meshesh = AssetLoader::load_gltf("D:/3D Modele/AetherBottleVent/Export/AetherBottle.Vent.gltf");

    // Initialize the meshes in the scene
    for mesh in &mut meshesh {
        window.render_device.init_mesh(mesh);
    }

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
        transform.turn_xy(0.0, 1.0);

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
        window.render_device.bind_shader_program(&mut mesh_shader); // Bind the mesh shader
        for mesh in &mut meshesh {
            window.render_device.draw_mesh(&mut transform, mesh); // Draw each mesh with the current transformation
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
    for mesh in &mut meshesh {
        window.render_device.dispose_mesh(mesh, true);
    }
    window.render_device.dispose_render_target(&mut render_target);
    window.render_device.dispose(); // Dispose of the window and device resources
}
```