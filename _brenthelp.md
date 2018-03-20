As promised, here is my write-up on how to install Marlin on the D6/Monoprice Ultimate. This covers the 1.x.x branch. My build was 1.8.5. If you choose to go 1.x bugfix, your mileage may vary and if you choose to go 2.0 you're on your own for the time being. Standard disclaimer: These instructions worked for me. If you attempt to follow them and somehow manage to brick your printer, burn your house down, summon an eldritch terror, etc. I AM NOT RESPONSIBLE. (If, however, you manage to summon Lisa, from Weird Science, send her my way. I'll take full responsibility for that. ;-) )

First thing first, you need to download and install the prerequisites. First get the Arduino IDE from https://www.arduino.cc/en/Main/Software and install it. Once that is installed, you need to get the Marlin source. Hop over to https://github.com/MarlinFirmware/Marlin/tree/1.1.x and click the green "Clone or Download" button and grab a zip file.

Now extract the Zip to a folder on your computer where you can easily find it. Go into the folder, into the "Marlin" sub-folder, and into the "example_configurations" folder. Scroll down to the "Wanhao" folder, and in that folder you'll find the "Duplicator 6" folder. In this folder you'll find 2 files:

Configuration.h and
Configuration_adv.h

Copy both of these files back to the "Marlin" folder where you find all the other .h & .cpp files. Choose "yes" when you are asked to overwrite the existing files.

No scroll through the "Marlin" folder util you find the "Marlin.ino" file. It's icon will be a teal circle with the infinity symbol inside it. Double click on that file to open the source in the Arduino IDE.

You will see that a bunch of files have opened on different tabs. Before we do any editing, we need to install another pre-req. In the Menu bar, click the "Sketch" menu, then click "Include Library" and "Manage Libraries". The library manager will open. At the top there will be two drop-downs and a text input box that says "Filter Your Search". Leave the "Type" and "Topic" dropdowns set to all. In the "Filter your search" box type U8GLib. You will be left with around 4 results. You want the one that says "U8glib by oliver". You will want to click the text box for that library and a version dropdown will appear either at the lower left or lower right of the box. Select the newest version and then click the "Install" button to the right of the dropdown. At the time of this writing version 1.19.1 is the newest. Now click the "Close" button at the lower right of the Library Manager window.

Now we have a choice. We can either accept the defaults as they are and compile the firmware, which will work fine for most people, or we can make some customizations.

To compile as-is, click the "Sketch" menu, then select "Verify/Compile" to start the process. It will take a couple of minutes to complete, and will scroll status messages through the black bar at the bottom of the screen. When it is finished, you click the "Sketch" menu again, and select "Export Compiled Binary". Watch the status area at the bottom of the Arduino IDE for the “Done Compiling” message. This appears on the teal line between the editor window and the black status area. There should now be a file in the Marlin folder with all the .h and .cpp files calld “Marlin.ino.mega.hex”. This file can then be uploaded to your printer via any of the normal firmware update methods. I won't cover those here since there are plenty of tutorials out there.

If you choose to customize, you want to read through the Configuration.h and Configuration_adv.h files. All of the options are commented. DO NOT TOUCH ANY OTHER FILES unless you are an experienced programmer and know what you're doing. YOU HAVE BEEN WARNED.

I am not going to go over all of the configuration options, but I will point out several of the ones that are relevant to our printers. Line numbers mentioned below are approximate as these files may change based on edits, additions, version numbers, etc. The attribute names should not change in the 1.x.x branch.

Any lines that being with // are commented out. This means they are disabled and will have no effect on the firmware. To change these attributes, you must remove the // at the beginning of the line. You will see several commented out lines that include a #define directive followed by an attribute name followed by a #if ENABLED(ATTRIBUTE) #endif code block. as long as the #define is commented out, the #if #endif lines are essentially disabled. Read the descriptions of what the blocks do before you uncomment a #define directive and remember that this file was already edited by dot-bob to work with a D6 before being merged into the Marlin release tree.

In Configuration.h:

Line 127, "CUSTOM_MACHINE_NAME" whatever you set this attribute to will show on the front LCD display. You're free to go wild with this one. Just remember the LCD has a fixed width.

Lines 318 to 323, HEATER_0_MINTEMP & BED_MINTEMP: These are safety directives that test for working temp sensors. For your own safety, do not change them.

Line 328, HEATER_0_MAXTEMP: This is a hard limit for your maximum extruder temp. I do not recommend taking this any higher than 320, and only take it that high if you plan to print exotic filaments with an all-metal hot-end. Otherwise leave it at 275.

Line 333, BED_MAXTEMP: This is a hard limit for your maximum bed temp. Mine is set to 120. You likely won't need to go any higher than that, even with exotics.

Lines 335 - 377, PIDTEMP: These are the Extruder PID settings. If you run PID tuning on your Extruder you can hard-code the values in the firmware here.

Line 379 - 423, PIDTEMPBED: These are Buildplate PID settings. If you run PID tuning on your buildplate, you can hard-code those setting here.

Lines 439 - 458, THERMAL_PROTECTION_(HOTENDS/BED): These are enables for thermal runaway protection. To avoid burning down your house, leave these enabled. If you thermistor/heater cartridge fails or falls out the code enabled by these directives will shut the printer down before serious damage can occur.

Line 459 - 536, Mechanical and Movement settings: Leave these at default. Changing them will cause you to be unable to print.

Line 542, DEFAULT_AXIS_STEPS_PER_UNIT: This is an array where you define your E-Steps for X, Y, Z, and Extruder. If you go through precise e-step calibration you can hard-code your values for each axis here. Otherwise leave these at default.

Line 549, DEFAULT_MAX_FEEDRATE: This sets overridable soft limits on the maximum feedrates for each axis.

Lines 567-569, Acceleration. Leave these as-is unless you have a good reason to change.

Lines 584-736 deal with Z-Probes. If you have an inductive probe, bltouch, etc. visit the link in the comment section around line 590 for details. I don't have a Z-Probe so I haven't dealt with this section.

Lines 738 - 789, Leave alone. These deal with hardware specific items that can't be changed on our control boards.

Lines 797-802, (X/Y/Z)_(MIN/MAX)_POS: If you use an oversize fan duct/probe bracket that bumps into something limiting your print area, you can hard-code hard limits here. Through testing on my printer, my Z-Axis can't go any lower than 170 without grinding, so I have Z_MAX_POS set to 170.

Lines 837-842, FILAMENT_RUNOUT_SENSOR: If you have a sensor to detect when you are out of filament, you can enable the #define here and set electronic details about the sensor here.

Lines 844 – 1054 deal with bed leveling algorithms. These should be left at default unless you either have a Z-Probe or have read through the detailed Marlin documentation on bed leveling. (See here: http://marlinfw.org/docs/features/auto_bed_leveling.html)

Line 1055 – end of file: Here there be dragons! (Everything from here to the end of the file is hardware specific and should not be changed under all but extraordinary circumstances.)

Configuration_ADV.h:

Unless noted below, leave all settings at default.

Line 391, MANUAL_FEEDRATE: This setting allows you to change how fast move commands issued from the LCD menu/encode wheel move the various axis.

Liens 466 – 468, ENCODER_(…) These items let you fine tune the behavior of moves issued from the LCD by turning the encode wheel. If you move the wheel faster than limits set here the distance moved is multiplied by 10 or 100 based on the which setting you change. Each “tick” of the encode wheel as you rotate is considered a “step” for these settings.

Line 479, STATUS_MESSAGE_SCROLLING: Uncomment this #define if you want long status messages to scroll on the LCD rather than be truncated.

Line 523-562, SDCARD_SORT_(...): These lines control how files on the SD card are sorted on the LCD Menu. See comments in file for each option for details.

Line 598, SD_REPRINT_LAST_SELECTED_FILE: Uncomment to add an LCD menu item to reprint the last file selected from the SD Card.

Lines 674 – 710, LIN_ADVANCE: This section deals with tuning the “Linear Advance” feature of Marlin. This feature changes the extrusion behavior. Rather than using steps, retraction, and re-priming, you calibrate several parameters of each filament you use and set those parameters, and the firmware calculates an optimal feed rate to maintain precise and constant extrusion rates. If you only print with a single filament, you can calibrate these values and hard-code them here. Otherwise, you can calibrate for each filament, put a sticker on the spool, keep a notebook, whatever, then alter your start G-Code to send the calibrated Linear Advance settings for that filament. (See here for more details: http://marlinfw.org/docs/features/lin_advance.html)

Lines 733 – 741, G2/G3 Arc Support: As you probably already know, most every slicer out there turns circles into a group of line segments, giving parts a “faceted” appearance amd producing holes that are not quite the right size. If you uncomment the #define ARC_SUPPORT at line 735, this adds the G2 and G3 gcode commands to produce true arcs, eliminating the facets. Unfortunately there are no slicers out there (apart from a development branch of Slic3r) that support arcs directly at this time. There are, however, post-processing tools that will scan your g-code and turn interpolated sectional moves into smooth arcs. (See http://marlinfw.org/docs/gcode/G002-G003.html, https://github.com/manticorp/GcodeArcOptimiser, and https://github.com/Ultimaker/CuraEngine/issues/429 for more info.)

Line 763, HEATERS_PARALLEL: Uncommenting this line will allow the printer to activate the bed and hot-end heaters at the same time. USE WITH CAUTION!!! Uncommenting this option will cause your printer to draw significantly more current during heating, likely accelerating relay failure at the minimum, possibly causing the power supply to overload and burn out, or worse (tripped breaker, controller damage, printer fire, summoning Cthulhu…)

Lines 871 – 908, Advanced Pause: This is an experimental feature for parking the nozzle during a pause to enable a filament change, or drop in additions to your print (LEDs, Magnets, Motors, weights, bearings, etc. Just make sure that if you use magnets, you add a drop of superglue with each magnet or make sure your nozzle is not magnetic. Brass nozzles are not magnetic, but some of the hardened steel ones are. Some magnets are strong enough to jump several inches to latch onto a magnetic part.)

Lines 1319 – 1350, Filament width sensor: This is a neat function that works along with both linear advance and regular extrusion methods. It uses a special sensor to measure the shadow of the filament to keep a real-time measurement of the filament width. I do not believe this is supported by our boards without modification. I only mention it as it is a notable feature and may be an option for those not afraid to grab a soldering iron and void their warranty (such as it is…).

Lines 1414 – 1437, User-defined menu items: These lines allow you to define custom menu options that execute custom g-code sequences. For instance, you could add a menu item called “Prime” that would heat the nozzle and extrude a set length of filament. Several examples are given on these lines. Note that the #define CUSTOM_USER_MENUS must be uncommented to enable these options.

If you’ve reached this point, you should now have a much better understanding of what Marlin can do for you, and you are ready to make your own version.

Save your modified Configuration.h and Configuration_adv.h
Go to the “Sketch” menu, select “Verify/Compile” (CTRL+R or the check mark icon in the upper left of the toolbar. Check the black status area for errors/warnings and if everything is fine, you’re ready to create the binary file.
Click “Sketch”, then “Export compiled binary” (CTRL+ALT+S). There should now be a file in the Marlin folder with all the .h and .cpp files calld “Marlin.ino.mega.hex”. This is the compiled binary file that you send to your printer using any of the firmware update methods document on the internet.

Source: https://www.facebook.com/groups/470637449795481/permalink/779669652225591/