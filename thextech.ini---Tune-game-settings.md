**thextech.ini** - is the settings file you can find at the "settings" subdirectory while running the game. Together with settings you can easily set up at the game options directly, there are several settings you may tune in the settings file directly before starting the game.

# [main]
This section contains generic settings of the game.
- **release=** - (`integer`) Contains the internal SMBX number of the engine. Just a constant.
- **full-screen=** - (`true/false`) Start the game in a full-screen mode.
- **frame-skip=** - (`true/false`) Enable the frame-skipping feature that should help resolve problems of the slow game speed on slow machines.
- **show-fps=** - (`true/false`) Enable the FPS number display at the left-top corner. If the flag was set into the `true`, you will see the green-font number at the left-top corner that indicates the current framerate.

# [gameplay]
This section contains gameplay options.
- **ground-pound-by-alt-run=** - (`true/false`) When this flag is enabled, the purpure Yoshi's ground point will be activated by the Alt-Run key instead of the Down. This feature should help players not die accidentally because of unexpected activation of the ground-point in the hope to simply duck while in the air.

# [joystick]
This section contains some general joystick-related options.
- **enable-rumble=** - (`true/false`) Allow using the gamepad's rumble.
- **enable-battery-status=** - (`true/false`) Show the wireless gamepad battery status if available.

# [render]
This section allows you to set up the video working.
- **render=** - (`0/1/2`) Allows you to set one of the available rendering modes:
  - 0 - Software rendering mode
  - 1 - Hardware-accelerated mode (default), automatically falls back into the software rendering mode if not available.
  - 2 - Hardware-accelerated mode with vertical synchronization is enabled.

# [sound]
This section allows you to set up the audio output options.
- **sample-rate=** - (`integer`) Allows you to specify the audio output sample rate, the 44100 is a default option.
- **channels=** - (`integer`) Allows you to specify how many audio channels you have: 1 - mono, 2 - stereo, 5 and ore - 3D sound.
- **format=** - (`s8 / pcm_s8 / u8 / pcm_u8 / u16 / pcm_u16 / s32 / pcm_s32 / float32 / pcm_f32`) Set the output sample format.
- **buffer-size=** - (`integer`) The size of the output buffer. Set the smaller value to reduce the latency, or set the bigger value if you hear the choppy sound output. 512 is the default buffer size.

# [effects]
This section allows you to enable or disable certain graphical effects
- **enable-bowser-iiird-screen-shake=** - (`true/false`) Enable the screen shaking effect when Bowser III'rd stomps the ground.
- **enable-thwomp-screen-shake=** - (`true/false`) Enable the screen shaking effect when the thwomp fall down to the ground.
- **enable-yoshi-ground-pound-screen-shake=** - (`true/false`) Enable the screen shaking effect when the Purple Yoshi stomps the ground using a ground pound skill.

# Other sections
There are other sections like player-x-keyboard, player-x-joystick, joystick-uuid-x-y, etc. that specifies the player's controls.