**thextech.ini** - is the settings file you can find at the "settings" subdirectory while running the game. Together with settings you can easily set up at the game options directly, there are several settings you may tune in the settings file directly before starting the game.

# [main]
This section contains generic settings of the game.
- **release=** - (`integer`) Contains the internal SMBX number of the engine. Just a constant.
- **full-screen=** - (`true/false`) Start the game in a full-screen mode.

# [video]
_Since TheXTech 1.3.5.2_
- **render=** - (`sw/hw/vsync`) Allows you to set one of the available rendering modes:
  - `sw` - Software rendering mode
  - `hw` - Hardware-accelerated mode (default), automatically falls back into the software rendering mode if not available.
  - `vsync` - Hardware-accelerated mode with vertical synchronization is enabled.
- **background-work** - (`true/false`) Keep the game working always, even without a window focus.
- **background-controller-input** - (`true/false`) Allow game controller input work even window hasn't a focus.
- **frame-skip=** - (`true/false`) Enable the frame-skipping feature that should help resolve problems of the slow game speed on slow machines.
- **show-fps=** - (`true/false`) Enable the FPS number display at the left-top corner. If the flag was set into the `true`, you will see the green-font number at the left-top corner that indicates the current framerate.
- **scale-down-all-textures** - (`true/false`) Enable the optimization that will 2x scale-down all texture in the memory. This option allows to majorly reduce the RAM usage, however, in some cases, textures may be distorted or smoothed. Use this option on low-end devices only as game may stuck or even crash without this optimization enabled.
- **display-controllers** - (`true/false`) Enable the displaying of a game controller input state at the left-bottom (or the right-bottom for second player). For supported controllers, the battery status will be shown too.
- **battery-status** - (`off/fullscreen-low/low/fullscreen/on`) Enable the device battery status show up at the right-top corner. It gets red when device has power lower than 35%.
  - **off** - Don't show battery status (default)
  - **fullscreen-low** - Show at fullscreen and when has a power leve less than 35%
  - **low** - Show when has a power leve less than 35%
  - **fullscreen** - Show at fullscreen always
  - **on** - Show always

# [gameplay]
This section contains gameplay options.
- **ground-pound-by-alt-run=** - (`true/false`) When this flag is enabled, the purpure Yoshi's ground point will be activated by the Alt-Run key instead of the Down. This feature should help players not die accidentally because of unexpected activation of the ground-point in the hope to simply duck while in the air.
- **world-map-stars-show-policy** - (`hide/dont-show/collected-only/show/show-all`) _Since TheXTech 1.3.5.2_ Globally specify the per-level stars count showing policy on the world map. **Note:** The compat.ini option (or WLDX option) will override this value if different than `unspecified` value providen.
  - **hide** / **dont-show** - Don't display collected and amount stars at all.
  - **collected-only** - Show collected stars only at the level
  - **show** / **show-all** - Show collected and available stars at the level.
- **compatibility-mode** - (`native/smbx2/smbx13`) _Since TheXTech 1.3.5.2_. Specify the global compatibility level (will affect the general behavior of the gameplay and the logic).
  - **native** - TheXTech default behavior, all vanilla bugfixes (except broken and experimental) enabled.
  - **smbx2** - All vanilla bugfixes except these got fixed at SMBX2 project will be disabled.
  - **smbx13* - All vanilla bugfixes will be disabled to represent the full SMBX 1.3 behavior.

# [speedrun]
_Since TheXTech 1.3.5.2_
- **mode** - (`0/1/2/3`) Enable the speedrun timer with specific mode.
  - 0 - Speedrun system is disabled
  - 1 - Speedrun system enabled with Mode 1 (TheXTech Native)
  - 2 - Speedrun system enabled with Mode 2 (SMBX2-like behavior)
  - 3 - Speedrun system enabled with Mode 3 (SMBX 1.3 behavior)
- **semi-transparent-timer** - (`true/false`) Show the speed-run timer using a semi-transparent font.

# [joystick]
This section contains some general joystick-related options.
- **enable-rumble=** - (`true/false`) Allow using the gamepad's rumble.
- **enable-battery-status=** - (`true/false`) Show the wireless gamepad battery status if available.

# [sound]
This section allows you to set up the audio output options.
- **sample-rate=** - (`integer`) Allows you to specify the audio output sample rate, the 44100 is a default option.
- **channels=** - (`integer`) Allows you to specify how many audio channels you have: 1 - mono, 2 - stereo, 5 and ore - 3D sound.
- **format=** - (`s8 / pcm_s8 / u8 / pcm_u8 / u16 / pcm_u16 / s32 / pcm_s32 / float32 / pcm_f32`) Set the output sample format.
- **buffer-size=** - (`integer`) The size of the output buffer. Set the smaller value to reduce the latency, or set the bigger value if you hear the choppy sound output. 512 is the default buffer size.
- **disable-sound** - (`true/false`) _Since TheXTech 1.3.5.2_. Disable the sound entierly.

# [effects]
This section allows you to enable or disable certain graphical effects
- **enable-bowser-iiird-screen-shake=** - (`true/false`) Enable the screen shaking effect when Bowser III'rd stomps the ground.
- **enable-thwomp-screen-shake=** - (`true/false`) Enable the screen shaking effect when the thwomp fall down to the ground.
- **enable-yoshi-ground-pound-screen-shake=** - (`true/false`) Enable the screen shaking effect when the Purple Yoshi stomps the ground using a ground pound skill.

# Other sections
There are other sections like player-x-keyboard, player-x-joystick, joystick-uuid-x-y, etc. that specifies the player's controls.

# Deprecated settings
There are settings got deprecated/replaced/removed since specific version number

# [main]
**These parameters moved into [video] section since TheXTech 1.3.5.2**
- **frame-skip=** - (`true/false`) Enable the frame-skipping feature that should help resolve problems of the slow game speed on slow machines.
- **show-fps=** - (`true/false`) Enable the FPS number display at the left-top corner. If the flag was set into the `true`, you will see the green-font number at the left-top corner that indicates the current framerate.

# [render]
**REMOVED since 1.3.5.2. Please use the [video] section instead.**

This section allows you to set up the video working.
- **render=** - (`0/1/2`) Allows you to set one of the available rendering modes:
  - 0 - Software rendering mode
  - 1 - Hardware-accelerated mode (default), automatically falls back into the software rendering mode if not available.
  - 2 - Hardware-accelerated mode with vertical synchronization is enabled.
