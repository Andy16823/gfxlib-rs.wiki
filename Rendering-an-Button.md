The following code demonstrates how to render a button control using a separate render target. The projection and view matrices are customized using a dedicated camera for the render target. This render target is then displayed as a texture in the main window.

```RUST
struct ShaderArgs {
    pub font_shader : ShaderProgram,
    pub rect_shader : ShaderProgram,
    pub solid_rect_shader : ShaderProgram,
}

fn draw_button(window : &mut Window, render_target : &mut RenderTarget, text : &str, font : &mut Font, mut shaders : ShaderArgs) {

    //Create an own camera for the button with the dymensions of the button
    let mut camera = OrthographicCamera {
        size: Vector3::new(render_target.size.x as f32, render_target.size.y as f32, 0.0),
        position: Vector3::new(0.0, 0.0, 0.0),
        near: 1.0,
        far: -1.0
    };

    //Set the viewport and the camera
    window.render_device.set_viewport(Viewport{
        size: render_target.size
    });
    window.render_device.set_camera(&mut camera);

    //Render the Button
    window.render_device.bind_render_target(*render_target);
    window.render_device.clear_color(Vector4::new(0.0, 0.0, 0.0, 0.0));
    window.render_device.clear();
    window.render_device.bind_shader_program(&mut shaders.solid_rect_shader);
    let transform = Transform2D::new(Vector2::new(0.0, 0.0), 0.0, Vector2::new(240.0, 160.0));
    window.render_device.fill_rect(transform, Vector4::new(0.15, 0.15, 0.15, 1.0));
    window.render_device.bind_shader_program(&mut shaders.font_shader);
    window.render_device.draw_text2d(Vector2::new(0.0, 0.0), text, 0.5, Vector4::new(1.0, 1.0, 1.0, 1.0), font, gfx::graphics::TextAlignment::MiddleCenter);
    window.render_device.bind_shader_program(&mut shaders.rect_shader);
    window.render_device.draw_rect(transform, 2.0, Vector4::new(0.0, 0.0, 0.0, 1.0));
    window.render_device.unbind_shader_program();
    window.render_device.unbind_render_target();
}


fn main() {
    let mut window = Window::new(800, 600, "Button Example", true);
    window.render_device.disable_depth_test();

    let mut camera = OrthographicCamera {
        size: Vector3::new(800.0, 600.0, 0.0),
        position: Vector3::new(0.0, 0.0, 0.0),
        near: 1.0,
        far: -1.0
    };

    let mut font = window.render_device.load_font("C:/Users/andy1/Downloads/ARIAL.ttf", 48);

    let mut button_rt = window.render_device.create_render_target(240, 160);
    
    let mut font_shader = FontShader::build_shader_program();
    window.render_device.build_shader_program(&mut font_shader);

    let mut solid_rect_shader = SolidRectShader::build_shader_program();
    window.render_device.build_shader_program(&mut solid_rect_shader);

    let mut rect_shader = RectShader::build_shader_program();
    window.render_device.build_shader_program(&mut rect_shader);

    let mut texture_shader = Texture2DShader::build_shader_program();
    window.render_device.build_shader_program(&mut texture_shader);

    let mut screen_shader = ScreenShader::build_shader_program();
    window.render_device.build_shader_program(&mut screen_shader);

    let mut ellapsed_time = Instant::now();

    while !window.should_close() {
        window.poll_events();

        //Render our button before the main loop
        let shader_args = ShaderArgs {
            solid_rect_shader: solid_rect_shader.clone(),
            font_shader: font_shader.clone(),
            rect_shader: rect_shader.clone()
        };
        draw_button(&mut window, &mut button_rt, "Hello GFX!", &mut font, shader_args);

        let viewport = window.get_viewport();

        window.render_device.set_viewport(viewport);
        window.render_device.set_camera(&mut camera);
        window.render_device.clear_color(Vector4::new(0.07, 0.0, 0.05, 1.0));
        window.render_device.clear();

        let transform = Transform2D::new(Vector2::new(0.0, 0.0), 0.0, Vector2::new(240.0, 160.0));
        window.render_device.bind_shader_program(&mut texture_shader);
        window.render_device.draw_texture2drt(transform, &mut button_rt, Vector4::new(1.0, 1.0, 1.0, 1.0));
        window.render_device.unbind_shader_program();

        window.swap_buffers();

        println!("Render error {}", window.render_device.get_error());
    }

    window.render_device.dispose_render_target(&mut button_rt);
    window.render_device.dispose_font(&mut font);
    window.render_device.dispose_shader_program(&mut font_shader);
    window.render_device.dispose_shader_program(&mut solid_rect_shader);
    window.render_device.dispose_shader_program(&mut rect_shader);
    window.render_device.dispose_shader_program(&mut texture_shader);
    window.render_device.dispose();
}
```
In this example, an orthographic camera is created to match the size of the render target. The render target is then set as the destination for rendering operations and cleared with a transparent color. The button is drawn as a filled rectangle with a specified color, and the text is rendered on top of it. Finally, the main render target is rebound for subsequent rendering operations.

This approach allows UI elements like buttons to be created in separate render targets and displayed as textures within the main scene. It enables flexible design and placement of UI components within the application.