# Machine Duniya

A mobile-first machine design playground for Mohd Sohail Baig. Written in plain HTML, CSS and JavaScript: no dependencies and no build step.

## Open the workshop

Open `index.html` in a modern browser, or use the GitHub Pages deployment. All UI and lessons are simple English.

## First experiment

1. Press RUN on the starter design.
2. The 32-tooth motor runs at 30 RPM. The 64-tooth gear runs at -15 RPM.
3. Its belt drives a 32-tooth wheel at -30 RPM, lifting the connected weight.
4. Reverse the motor slider to lower the load.
5. Stop, drag a gear, resize it, or change its color and angle.

## Editing

- Add motors, small or large gears, weights and levers from the palette.
- Drag parts on the grid. Nearby gear rims snap together.
- The inspector sets size, rotation and color for the selected part.
- Belt: tap two wheels. Select a belt from the part list or tap its span. Drag to move both wheels together; Size changes its span, Rotation turns it around the first wheel, and Part color recolors it. Belts stay connected to their wheels.
- Winch: tap a wheel, then a weight below it. Negative wheel speed lifts the load.
- Use the part selector if a part is difficult to tap on a small screen.
- Switch among midnight, neon and copper themes.
- Save/Load uses one localStorage slot in this browser. Export/Import JSON transfers a design between devices. Import replaces the design; export first to keep a backup.

## Physics-lite scope

Gears share a common tooth module. Tooth count is radius / 3 * 4. Meshed gears reverse direction; output speed is input speed times the ratio of tooth counts. Open belts preserve direction and use the same radius ratio. A graph propagates speed from motors. Inconsistent drives jam to zero speed.

Shafts are fixed. There is no inertia, gravity, belt slip, torque limit, mass calculation, stress analysis or collision solver. Winch lift is clamped and measured in canvas pixels, not metres. Levers can be moved, resized and rotated manually but do not transmit simulated force. This is for learning, not safe engineering design.

## Extend the code

Everything is in `index.html`, split into six commented sections:

1. State and English lessons
2. Fixed-shaft speed graph (`simulate`)
3. Pointer editing and snap behavior
4. Canvas rendering (`draw`)
5. UI controls
6. Versioned design schema, validation and storage

New parts need a lesson, palette button, renderer, and validation rule. Add transmission rules in `simulate`. Keep JSON `version` explicit when changing the schema. Local saves use `machine-duniya-v1`. No data is sent to a server.

## Smoke checks

RUN should show 30, -15, -30 RPM and raise the load. Reverse to lower. Save, clear and load should restore all parts and links. Export, clear and import should restore the same design. Invalid JSON should show an error without replacing the design.
