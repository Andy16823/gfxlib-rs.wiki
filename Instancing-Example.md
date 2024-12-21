In this example you can see how to instantly render a sprite. This makes it very efficient to render thousands of sprites with just one opengl draw call. You can also see how you can transform or edit the individual instances. 

```RUST
fn main() {
    // Create a window with dimensions 800x600 and the title "Batch Example"
    let mut window = Window::new(800, 600, "Batch Example", true);

    // Initialize a camera with fixed size and position
    let mut camera: OrthographicCamera = OrthographicCamera {
        size: Vector3::new(800.0, 600.0, 0.0), // Camera's viewport size
        position: Vector3::new(0.0, 0.0, 0.0), // Initial position
        near: 1.0, // Near clipping plane
        far: -1.0 // Far clipping plane
    };

    // Load a sprite sheet to be used for rendering
    let mut sprite_sheet = ImageTexture::load_from_file("C:/Users/andy1/Downloads/MainGuySpriteSheet.png");
    window.render_device.load_texture(&mut sprite_sheet);

    // Create a screen shader that will render the render target to the scene
    let mut screen_shader = ScreenShader::build_shader_program();
    window.render_device.build_shader_program(&mut screen_shader);

    // Create a shader for rendering batched 2D textures
    let mut texture2d_batch_shader = Texture2DBatchShader::build_shader_program();
    window.render_device.build_shader_program(&mut texture2d_batch_shader);
    
    // Create a render target where sprites will be rendered
    let mut render_target = window.render_device.create_render_target(800, 600);
    
    // Create a sprite batch and add instances to it
    let mut centered_instance = -1;
    let mut sprite_transform = Transform2D::new(Vector2::new(0.0, 0.0), 0.0, Vector2::new(32.0, 32.0)); // Set the initial transform for the sprite
    let sprite_color = Vector4::new(1.0, 1.0, 1.0, 1.0); // Define the sprite's color
    let sub_image = utils::get_subimage(&mut sprite_sheet, 3, 4, 0, 0); // Extract a sub-image from the sprite sheet for rendering (e.g., for animation frames)
    let uv_transform = utils::calculate_uv_transform(124.0, 144.0, sub_image.x, sub_image.y, sub_image.widht, sub_image.height); // Convert the sub-image into UV coordinates for texture mapping
    let mut sprite_batch = Texture2DBatch::new();

    // Loop to populate the sprite batch with instances, positioned on a grid
    for y in -49 .. 49  {
        for x in -49 .. 49  {
            sprite_transform.set_position_xy(x as f32 * 48.0, y as f32 * 48.0); // Set the position for each instance to avoid overlapping
            let instance_index = sprite_batch.add_instance(sprite_transform.get_model_matrix(), sprite_color, uv_transform); // Add the instance to the batch and store its index
            if x == -2 && y == 0 {
                centered_instance = instance_index; // Track the instance at the center of the grid
            }
        }
    }
    window.render_device.load_texture2d_batch(&mut sprite_batch);

    // Timing for frame rate calculation
    let mut ellapsed_time = Instant::now();

    // Main rendering loop
    while !window.should_close() {
        window.poll_events(); // Process window events
        let viewport = window.get_viewport();

        // Update the centered sprite instance
        sprite_transform.set_position_xy(0.0, 0.0);
        sprite_transform.set_scale_xy(48.0, 48.0); // Scale the sprite
        sprite_transform.turn(1.5); // Apply rotation
        let new_instance = Texture2DInstance {
            transform: sprite_transform.get_model_matrix(),
            color: Vector4::new(1.0, 1.0, 0.0, 1.0), // Set a different color for the central sprite
            uv_transform: uv_transform
        };
        window.render_device.update_texture2d_batch_instance(&mut sprite_batch, centered_instance as isize, new_instance);

        // Update the viewport and set the camera for the matrices
        window.render_device.set_viewport(viewport);
        window.render_device.set_camera(&mut camera);

        // Bind the render target and clear it with a background color
        window.render_device.resize_render_target(&mut render_target, viewport.size.x, viewport.size.y);
        window.render_device.bind_render_target(render_target);
        window.render_device.clear_color(Vector4::new(0.0, 0.0, 0.0, 0.0));
        window.render_device.clear();

        // Draw the sprite batch to the render target
        window.render_device.bind_shader_program(&mut texture2d_batch_shader);
        window.render_device.draw_texture2d_batch(&mut sprite_sheet, &mut sprite_batch);
        window.render_device.unbind_shader_program();
        window.render_device.unbind_render_target();

        // Clear the window and draw the render target to the screen
        window.render_device.clear_color(Vector4::new(0.0, 0.0, 0.0, 1.0));
        window.render_device.clear();
        window.render_device.bind_shader_program(&mut screen_shader);
        window.render_device.draw_render_target(render_target);
        window.render_device.unbind_shader_program();

        // Measure and print frame time
        let ellapsed = ellapsed_time.elapsed().as_millis();
        ellapsed_time = Instant::now();
        println!("Frametime {} ms", ellapsed);

        // Swap the buffers to display the current frame
        window.swap_buffers();
    }

    // Clean up resources when the program exits
    window.render_device.dispose_shader_program(&mut screen_shader);
    window.render_device.dispose_shader_program(&mut texture2d_batch_shader);
    window.render_device.dispose_render_target(&mut render_target);
    window.render_device.dispose_image_texture(&mut sprite_sheet);
    window.render_device.dispose_texture2d_batch(&mut sprite_batch);
    window.render_device.dispose();
}
```