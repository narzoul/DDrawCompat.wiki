## Configuration files

DDrawCompat supports configuration since v0.4.0 and loads the following list of configuration files at startup:
1. **Global configuration**:  
%PROGRAMDATA%\\DDrawCompat\\DDrawCompat.ini
2. **User configuration**:  
%LOCALAPPDATA%\\DDrawCompat\\DDrawCompat.ini
3. **Directory configuration**:  
.\\DDrawCompat.ini
4. **Process configuration**:  
.\\DDrawCompat-_exename_.ini  
5. **Overlay configuration**:  
.\\DDrawCompatOverlay-_exename_.ini

**Note**: _exename_ is the name of the current executable file, without the .exe file extension. %PROGRAMDATA% and %LOCALAPPDATA% usually expand to "C:\\ProgramData" and "C:\\Users\\_username_\\AppData\\Local" respectively and may be hidden in File Explorer by default. If logging is enabled, the log file shows the fully expanded path of all configuration files.

Configuration files are not created automatically, except for the overlay configuration, as detailed in the Overlay section below. Note that any files created by DDrawCompat (including the log file and the overlay configuration file) may be redirected to %LOCALAPPDATA%\\VirtualStore\\\<path-to-app\> if the application is running without elevated privileges and is installed under a protected Windows directory (e.g., under Program Files).

## Format and semantics

All files are in text format similar to the INI file format, but without sections.

Settings are specified as name/value pairs, where the setting's name and its value are separated by an equals sign (`=`). Only one setting can be specified per line. In case of multi-valued settings, comma is used as the separator between values.

Some settings allow an additional integer parameter to be specified for some of their values. The parameter value can be optionally specified in parentheses following the setting value. If the parameter is not specified or invalid, a default value will be used instead.

All setting names and values are case-insensitive.

Comments can be started by a semicolon (`;`) or hashmark (`#`) and last until the end of the line. Spaces and tabs are allowed around separators and at the beginning and end of lines.

A valid setting specification overrides any previous value of the same setting. Invalid values are ignored, and the previous value is kept. If no valid value is given for a setting in any of the configuration files, its default value will be used.

## Overlay

Some of the settings can also be changed in-game via an overlay. Use the hotkey specified by the ConfigHotkey setting (Shift+F11 by default) to open or close the overlay. The overlay appears centered on the screen and can be used in windowed mode also. Its position cannot be changed.

While the overlay is open, mouse input is redirected to a new cursor that can be used to control it. Keyboard input is not redirected and will continue to be passed on to the application.

The overlay displays rows of settings, with the setting's name to the left, followed by a combo box showing its current value and allowing it to be changed. If the selected value allows a parameter to be specified, then the name of the parameter appears at the end of the row, followed by a horizontal scroll bar that can be used to change the parameter's value.

The row under the mouse cursor is highlighted by a yellow rectangle. Clicking anywhere inside it will focus the view on it, hiding the rest of the overlay window. This allows for a better preview of the changes. Clicking outside the row releases the focus.

The combo box dropdown can be opened by clicking on the box and can be closed by clicking outside the dropdown list. Clicking on any of the list elements immediately applies the new setting, without closing the dropdown list.

The parameter values can be changed by clicking or holding the left mouse button on the left or right arrow of the scroll bar. Clicking on the thumb track (between the arrows) will make the thumb jump immediately to the cursor's position. Holding down the left mouse button on the thumb track will make the thumb follow the cursor. All changes are applied immediately. The parameter's current value can be seen in parentheses within the combo box.

Note that the game should be continuously rendering in the background in order for any setting changes to be immediately visible. Visual glitches may occur when changing settings this way, possibly requiring an application restart to resolve.

The "Export" button saves the current settings to the overlay configuration file. The previous contents of the file (including any manual modifications) are discarded. Only the settings that can be changed through the overlay are exported. If a setting has the same value as the one specified by the base configuration files (1-4), then it will be commented out in the exported file.

The "Import" button reloads the settings from the overlay configuration file (loaded automatically on startup).

The "Reset all" button resets all settings to their base value, i.e., the value obtained from the base configuration files (1-4).

The above buttons are disabled (shown with a gray label) if clicking on them would have no effect.

The "Close" button or the "X" button closes the overlay. All changes are kept when the overlay is closed, until the application exits. Exported changes also persist across restarts.

## Settings

The following section shows the available setting names, descriptions, possible values and default values. If a possible value allows a parameter to be specified, then the permitted range of parameter values is shown as (_M_.._N_).

***

### AlignSysMemSurfaces
Aligns most system memory surfaces on a 32-byte boundary, which can improve performance when copying the surface between system and video memory. This option can be disabled mainly because some ancient drivers are known to be buggy and suffer a massive performance hit instead.

**Possible values**:
- `on`
- `off`

**Default**: `on`

***

### AlternatePixelCenter
Direct3D 9 and older versions have the (0, 0) pixel coordinate at the center of the top-left pixel instead of at the top-left corner of it. Therefore, applications should shift their vertex coordinates by a half pixel when trying to render a textured quad with perfect 1:1 texel-to-pixel mapping. Refer to the [Directly Mapping Texels to Pixels (Direct3D 9)](https://learn.microsoft.com/en-us/windows/win32/direct3d9/directly-mapping-texels-to-pixels) article of the Windows API documentation for details.

Unfortunately, many old applications didn't get this right, causing various display glitches, such as horizontal or vertical lines around sprite edges, or hard to read text. Resolution scaling, antialiasing and texture filtering overrides can make this issue worse. Enabling this setting may correct some of these glitches.

**Possible values**:
- `on`
- `off`

**Default**: `off`

***

### AltTabFix
May help in some cases where the application doesn't correctly restore its resources after alt-tabbing, usually resulting in missing objects or textures.

**Possible values**:
- `keepvidmem`: Prevent the application from losing video memory surfaces when minimizing from fullscreen mode.
- `off`

**Default**: `off`

***

### Antialiasing
Forces multisample antialiasing (MSAA) on Direct3D rendered content. May introduce visual glitches.

All values (except "off") allow a parameter value between 0 and 7 to select a quality level. The meaning of the quality levels is driver-specific and generally not well documented. The maximum quality level for each sample count is also driver dependent, but setting a higher value will automatically use the maximum supported value instead. Selecting an unsupported sample count will also fall back to using the highest supported sample count. Check the log file to see the sample counts and their respective maximum quality levels supported by the driver, e.g.: "Supported MSAA modes: msaa(7), msaa2x(4), msaa4x(2), msaa8x(2)". The default quality level is 7.

Not all drivers support downsampling multisampled depth buffers. This prevents accessing such depth buffers via the CPU, possibly causing display issues in some games. If CPU access is requested in such a case, the following message will appear in the log file: "Warning: Resolving multisampled depth buffers is not supported by the GPU. Disable antialiasing if experiencing visual glitches". Try using a higher ResolutionScale setting instead of antialiasing in this case.

**Possible values**:
- `msaa`(0..7): Enable MSAA with a driver-specific sample count, depending on the quality level specified by the parameter.
- `msaa2x`(0..7): Enable MSAA with 2 samples and the quality level specified by the parameter.
- `msaa4x`(0..7): Enable MSAA with 4 samples and the quality level specified by the parameter.
- `msaa8x`(0..7): Enable MSAA with 8 samples and the quality level specified by the parameter.
- `off`: Disable MSAA.

**Default**: `off`

***

### BltFilter
Specifies the scaling filter to be used by DirectDraw when stretching or shrinking 2D images on the GPU. CPU scaling always uses point filtering.

**Possible values**:
- `point`: Use point filtering.
- `bilinear`: Use bilinear filtering.

**Default**: `point`

***

### ConfigHotkey

Specifies the hotkey for opening and closing the configuration overlay.

Possible values include most of the VK_* constants specified on the [Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes) article of the Windows API documentation. Use the name of the VK_* constant without the VK_ prefix (e.g. `tab` instead of `VK_TAB`). Alphanumeric characters (A-Z and 0-9) can be specified as-is. Mouse buttons are not supported.

VK_SHIFT, VK_CONTROL, VK_MENU and their left- and right-hand variants are considered modifier keys. A non-modifier key is always required, and can optionally be prefixed by one or more modifier keys, using plus (`+`) as a separator character. For example, `shift+menu+c` is a valid hotkey.

Set to `none` or an empty value to disable the hotkey.

**Default**: `shift+f11`

***

### CpuAffinity

Specifies the list of logical CPU cores that the process can be scheduled on. Many old games have problems running on multiple CPU cores and don't scale well with them anyway, so it's recommended to keep the default single processor affinity in most cases, unless experiencing performance problems.

**Possible values**:
- `all`: Enable scheduling on all logical CPU cores.
- _N_: Enable scheduling on the logical CPU core identified by _N_, which is an integer between 1 and the number of logical CPU cores in the system. The maximum supported value for _N_ is 32, even if the system has more cores. Multiple values are allowed.

**Default**: `1`

***

### DesktopColorDepth

Color depth to emulate when the application is in windowed mode. Useful for some applications that require a specific color depth to be set for windowed mode.

**Possible values**:
- `initial`: Use the color depth of the desktop at startup. This can be an emulated color depth set in the application's compatibility settings.
- `8`: Use 8-bit color depth (256 colors).
- `16`: Use 16-bit color depth.
- `32`: Use 32-bit color depth.

**Default**: `initial`

***

### DisplayFilter

Specifies the scaling filter to use when the internal display resolution set by the application doesn't match the resolution forced by the DisplayResolution setting. Scaling is always performed with 1:1 pixel aspect ratio, possibly leaving black bars on the sides of the screen.

**Possible values**:
- `point`: Use point filtering, i.e., simple pixel duplication/decimation.
- `bilinear`(0..100): Use bilinear filtering with the blur factor specified by the parameter. 0 is the least blurry, equivalent to [pixel mixing](https://entropymine.com/imageworsener/pixelmixing/). 100 is the blurriest, equivalent to the usual interpretation of bilinear filtering. The default parameter value is 0.

**Default**: `bilinear(0)`

***

### DisplayRefreshRate

Allows forcing a specific refresh rate for the display.

**Possible values**:
- `app`: Unforced. Allow the application to change the display refresh rate.
- `desktop`: Use the refresh rate set for the desktop in the registry.
- _N_: Use the refresh rate specified by the integer _N_, in Hz. The specified value must be supported by the display.

**Default**: `app`

***

### DisplayResolution

Allows forcing a specific resolution for the display.

**Possible values**:
- `app`: Unforced. Allow the application to change the display resolution.
- `desktop`: Use the resolution set for the desktop in the registry.
- _W_`x`_H_: Use the resolution specified by the integers _W_ (width) and _H_ (height), e.g. `1920x1080`. The specified value must be supported by the display.

**Default**: `desktop`

***

### DpiAwareness

Allows overriding the DPI scaling mode of the application. The specified value may fail to be applied if the compatibility settings of the executable also specify an override for the DPI scaling mode.

DDrawCompat does not support the various automatic DPI scalings performed by the system, so changing the default may cause problems, especially in fullscreen mode, but it may work for some windowed applications.

Refer to the [DPI_AWARENESS_CONTEXT](https://learn.microsoft.com/en-us/windows/win32/hidpi/dpi-awareness-context) article of the Windows API documentation for details.

**Possible values**:
- `app`: Unforced. Use the setting specified by the system.
- `unaware`: DPI unaware.
- `system`: System DPI aware.
- `permonitor`: Per monitor DPI aware.
- `permonitorv2`: Per monitor DPI aware v2.
- `gdiscaled`: DPI unaware with improved quality of GDI-based content.

**Default**: `permonitor`

***

### FontAntialiasing

Allows enabling or disabling font antialiasing. Some applications render text incorrectly when font antialiasing is enabled.

On startup, DDrawCompat automatically restores the font antialiasing setting of the system from the registry, and prevents the application from changing the setting for the entire desktop. Instead, the font antialiasing setting is applied only for the current application's windows.

Font antialiasing cannot be enabled for the application if it's disabled globally by the system.

**Possible values**:
- `app`: Unforced. Use the system setting at startup and allow the application to change it.
- `on`: Enable font antialiasing for the application.
- `off`: Disable font antialiasing for the application.

**Default**: `app`

***

### ForceD3D9On12

Allows disabling the native Direct3D 9 driver implementation of the GPU vendor, which forces the system to use the [D3D9On12](https://github.com/microsoft/D3D9On12) translation layer instead. D3D9On12 is an independent project and not supported here. This is an experimental setting, likely to introduce more problems than it solves.

Requires Windows 10 or newer, and a GPU that supports DirectX 12.

This setting does the same thing as my standalone project with the same name ([ForceD3D9On12](https://github.com/narzoul/ForceD3D9On12)), but also applies all fixes and enhancements of DDrawCompat.

**Possible values**:
- `on`
- `off`

**Default**: `off`

***

### FpsLimiter

Attempts to limit the frame rate of the application, which could be used to slow down some games that are running too fast or have e.g. physics issues at high frame rates.

The parameter value is in frames per second and defaults to 60.

**Possible values**:
- `off`: Do not limit the frame rate.
- `flipstart`(10..200): Limit frame rate by inserting a delay before presenting frames. May have higher input latency, but better compatibility than the `flipend` option. Only works with fullscreen applications that use page flipping for presentation.
- `flipend`(10..200): Limit frame rate by inserting a delay after presenting frames. Only works with fullscreen applications that use page flipping for presentation.
- `msgloop`(10..200): Limit frame rate by extending the message loop with additional waiting and processing of messages. Attempts to detect frames by catching updates to the primary surface outside of window procedures. May work for applications that render directly to the primary surface without page flipping. It might also allow the cursor to have an independent, unrestricted frame rate.

**Default**: `off`

***

### FullscreenMode

Allows choosing the presentation mode for fullscreen applications.

**Possible values**:
- `borderless`: Use a borderless window that covers the entire screen. Likely has better support for screen recording and faster alt-tabbing.
- `exclusive`: Enable exclusive fullscreen mode. Known to cause crashes when NVIDIA G-Sync is enabled.

**Default**: `borderless`

***

### LogLevel

Allows overriding the verbosity of DDrawCompat's logs.

**Possible values**:
- `none`: Disable logging. No new log files will be created, but existing log files are not removed.
- `info`: Enable informative and error logs only.
- `debug`: Enable low level debug logs. May consume a lot of disk space and negatively affects performance.

**Default**: `info` for Release builds, `debug` for Debug builds

***

### PalettizedTextures

Enables emulation of palettized textures, which is not supported natively by modern GPUs, and may be required by a few games. Converts palettized textures to 32-bit ARGB format. Mipmapping is currently not supported.

**Possible values**:
- `on`
- `off`

**Default**: `on`

***

### RemoveBorders

Removes window borders, which are sometimes unintentionally displayed in fullscreen games.

**Possible values**:
- `on`: Remove window borders.
- `off`: Don't remove window borders.

**Default**: `off`

***

### RenderColorDepth

Allows overriding the color depth used for Direct3D rendered content. 32-bit rendering can decrease color banding.

**Possible values**:
- `app`: Allow the application to set the color depth for rendering.
- `16`: Use 16-bit color depth for rendering.
- `32`: Use 32-bit color depth for rendering.

***

### ResolutionScale

Allows overriding the resolution used for Direct3D rendered content. May introduce visual glitches.

Note that setting a very high resolution can result in a significant performance drop and instability. It's usually better to limit the resolution to `display(1)` and use the Antialiasing setting for further visual improvements, if possible.

The maximum allowed resolution depends on the GPU's texture size limit.

The default parameter value is 1 in all cases.

**Possible values**:
- `app`(1..16): Use the integer scale factor specified by the parameter.
- `display`(-16..16): Use the ratio of the actual and emulated display resolutions as the base scale factor, and multiply it by the absolute parameter value. If the parameter is positive, the final scale factor is rounded up to the nearest integer, which can reduce the amount of visual glitches. If the parameter is 0, the final scale factor is set to 1.
- _W_`x`_H_: Use the ratio of the specified resolution value (e.g. `1920x1080`) and the emulated display resolution as the base scale factor, and multiply it by the absolute parameter value. If the parameter is positive, the final scale factor is rounded up to the nearest integer, which can reduce the amount of visual glitches. If the parameter is 0, the final scale factor is set to 1.

**Default**: `app(1)`

***

### ResolutionScaleFilter

Selects the downscaling filter used when CPU access is required for a resolution scaled render target.

This setting is meant to fix some visual glitches with resolution scaling, e.g. 3D characters that leave a pixel trail around them. It's recommended to keep the default point filter unless experiencing such issues, as it's faster and shouldn't have lower image quality than bilinear filtering.

**Possible values**:
- `point`: Point filtering.
- `bilinear`: Bilinear filtering.

**Default**: `point`

***

### SoftwareDevice

Allows overriding the device type used by Direct3D for software rendering. Hardware-accelerated device types (HAL and TnLHal) are not affected.

Check the "Using Direct3D device type:" info logs to find out which device type is used natively by an application.

The default setting replaces the Ramp device with the RGB device, since the Ramp device is not supported on recent Windows versions.

**Possible values**:
- `app`: Allow the application to select the device type.
- `hal`: Replace software devices with a hardware-accelerated (HAL) device. This may allow the use of settings such as Antialiasing, ResolutionScale and TextureFilter. Not supported for applications rendering in 8-bit color depth.
- `ref`: Replace software devices with the Reference Rasterizer (for debugging purposes). Requires a copy of d3dref.dll, which can be obtained e.g. from the DirectX 7 SDK.
- `rgb`: Replace software devices with the RGB device.

**Default**: `rgb`

***

### SpriteDetection

Allows the detection of Direct3D sprites (orthogonally projected texture images) in order to alleviate visual glitches when using the Antialiasing, ResolutionScale or TextureFilter settings. Sprites are often used for displaying menus, HUDs or background images in 3D games.

Antialiasing is automatically disabled for detected sprites, TextureFilter is replaced by SpriteFilter, and texture coordinates can optionally be fixed up by SpriteTexCoord.

Sprite detection only works with software vertex processing.

**Possible values**:
- `off`: Disable sprite detection.
- `point`: Detect point filtered polygons with identical Z coordinates as sprites.
- `zconst`: Detect all polygons with identical Z coordinates as sprites.
- `zmax`(0..100): Detect polygons with identical Z coordinates less than or equal to a certain threshold as sprites. The threshold is the parameter value divided by 100.

**Default**: `off`

***

### SpriteFilter

Overrides texture filtering for sprites detected by the SpriteDetection setting.

**Possible values**:
- `app`: Allow the application to specify the texture filtering.
- `point`: Force point filtering on sprites.
- `bilinear`: Force bilinear filtering on sprites.

**Default**: `app`

***

### SpriteTexCoord

Applies adjustments to the texture coordinates or texture sampling method of sprites detected by the SpriteDetection setting.

**Possible values**:
- `app`: No adjustments are applied.
- `clamp`: Clamp texture samples inside the texture boundary if the vertices' texture coordinates are within the texture boundary or less than 1 texel outside of it.
- `clampall`: Clamp all texture samples inside the texture boundary. Faster but less accurate than `clamp`.
- `round`(-50..50): Round texture coordinates to the nearest texel boundary after adding an offset to both components. The offset is the parameter value divided by 100 in texels.

**Default**: `app`

***

### SupportedResolutions

Overrides the list of supported resolutions. Affects both the resolutions reported to the application, as well as the resolutions it can set.

This can be useful for applications that can't handle too many supported resolutions, or that require support for resolutions not natively supported by the display. The latter also requires using the DisplayResolution setting to force a natively supported resolution.

Multiple values are allowed.

**Possible values**:
- `native`: Include all natively supported resolutions.
- _W_`x`_H_: Include the resolution specified by the integers _W_ (width) and _H_ (height), e.g. `1920x1080`.

**Default**: `native, 640x480, 800x600, 1024x768`

***

### TextureFilter

Overrides texture filtering for Direct3D rendered content. May introduce visual glitches.

**Possible values**:
- `app`: Use the application-specified filtering.
- `point`: Use point filtering.
- `bilinear`: Use bilinear filtering.
- `trilinear`: Use trilinear filtering.
- `af2x`: Use 2x anisotropic filtering.
- `af4x`: Use 4x anisotropic filtering.
- `af8x`: Use 8x anisotropic filtering.
- `af16x`: Use 16x anisotropic filtering.

**Default**: `app`

***

### ThreadPriorityBoost

Enables or disables dynamic thread priority boosts for threads. Refer to the [Priority Boosts](https://learn.microsoft.com/en-us/windows/win32/procthread/priority-boosts) article of the Windows API documentation for details.

Changing this setting may fix stuttering and performance issues in some games when using single CPU core affinity.

**Possible values**:
- `app`: Use the application or system settings.
- `off`: Disable dynamic thread priority boosts for all application threads.
- `on`: Enable dynamic thread priority boosts for all application threads.
- `main`: Enable dynamic thread priority boosts only for the main application thread.

**Default**: `off`

***

### VSync

Controls whether the application must wait for the previous page flip to finish before updating the primary surface again. This can be used for limiting the frame rate to the refresh rate (or a fraction of it) for fullscreen applications that use page flipping.

Note that DDrawCompat always uses V-Sync for presentation to the display itself, irrespective of this setting. If VSync is set to `off`, some frames will be discarded when the frame rate is higher than the refresh rate.

**Possible values**:
- `app`: Use the application settings.
- `on`(1..16): Wait for the previous page flip to finish before allowing the primary surface to be updated again. The parameter specifies the number of vertical blank invervals to wait for.
- `off`: Don't wait for the previous page flip to finish.

**Default**: `app`

***

### WinVersionLie

Allows overriding the Windows version information reported to the application. Some applications may work differently or refuse to run at all if they detect specific Windows versions.

The parameter value specifies an optional Service Pack number. 0 means no Service Pack, which is the default in all cases.

**Possible values**:
- `off`: Do not override the Windows version information.
- `95`(0..5): Use Windows 95 version information.
- `nt4`(0..5): Use Windows NT 4.0 version information.
- `98`(0..5): Use Windows 98 version information.
- `2000`(0..5): Use Windows 2000 version information.
- `xp`(0..5): Use Windows XP version information.

**Default**: `off`
