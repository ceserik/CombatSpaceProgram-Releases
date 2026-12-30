# Combat Space Program

No stupid game rules, only the laws of physics.

![A fighter in front of Jupiter](img/hero.jpg)

It's free. Download it for [Windows](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest/download/CombatSpaceProgram-launcher-windows.zip), [Linux](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest/download/CombatSpaceProgram-launcher-linux.zip) or [macOS](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest/download/CombatSpaceProgram-launcher-macos.zip).

[![Watch the trailer on YouTube](img/trailer.jpg)](https://youtu.be/YU-fR-Rszuc)

The trailer was filmed in the game. It's [on YouTube](https://youtu.be/YU-fR-Rszuc) in 1080p60, and you can also get the [original file](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/download/v0.23.0/CombatSpaceProgram-trailer.mp4), 203 MB.

I have made this game because the games I used to play a lot (War Thunder, World of Tanks, Kerbal Space Program, Battlestar Galactica Online) always had aspects I disliked. Therefore I took the best parts and removed all the annoying concepts.

This game is 0% pay to win, no tech tree, no premiums, no repairs and no in-game currency. It is just you, your skill and the ship you created from scratch. This game allows you to modify every parameter of your spaceship (only limited by the laws of physics). For example, bullets can be fully customized:

1. Amount of explosive filler
2. Amount of gunpowder
3. Tracer compound
4. Caliber

![Designing a bullet](img/bullet-designer.jpg)

So if you don't like the default bullets, you can always modify them to your liking. This is true for every spaceship component.

Rockets can be fully customized too:

1. Amount of explosive in the warhead
2. Size of the motor
3. Burn speed
4. Radar
5. Width

![Designing a rocket](img/rocket-designer.jpg)

![A torpedo and a long range rocket](img/two-rockets.jpg)

In other games where I liked that you could build your own ships, I really disliked the block approach. Here ships are built from parametric structural parts, which can be parametrized to take any shape. You don't have to mess with blocks.

![One hull part pulled into different shapes](img/any-shape.gif)

## Installing

Unzip it and run it, there's no installer. What you get is a small launcher. It downloads the game and starts it, and when there's a new version it gets that too. F1 shows the controls in the game.

Windows will probably complain that it doesn't know the program, because it isn't signed. Click More info and then Run anyway.

On macOS, try to open the app once, then go to System Settings > Privacy & Security, scroll down and press Open Anyway. If it claims the app is damaged, run `xattr -cr` on it in Terminal.

If nothing happens on Linux, do `chmod +x CombatSpaceProgram-Launcher.x86_64`.

If the launcher gives you trouble, the game itself is on the [releases page](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest) too, in the zips without "launcher" in the name.

Everyone in a match needs the same version of the game.

## Something broken?

[Open an issue](https://github.com/ceserik/CombatSpaceProgram-Releases/issues) and say which version you have and what system you're on. Ideas are welcome there too.

The source isn't public. The game uses Godot, .NET, LiteNetLib, the B612 font and star maps and photos from NASA, see [LICENSES.txt](LICENSES.txt).
