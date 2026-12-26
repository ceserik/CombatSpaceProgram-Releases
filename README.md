# Combat Space Program

No stupid game rules, only the laws of physics.

![A fighter in front of Jupiter](img/hero.jpg)

This is a multiplayer space shooter where you build your own ship first. Nothing in it has a health bar. A ship is made of 1 m blocks (bigger ones on the really big ships) and it works for as long as the right blocks are still there. Shoot off the thrusters and it can't turn. Hit the ammo and it blows up from the inside.

It's free. Download it for [Windows](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest/download/CombatSpaceProgram-windows.zip), [Linux](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest/download/CombatSpaceProgram-linux.zip) or [macOS](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/latest/download/CombatSpaceProgram-macos.zip). There is an Android version as well, but the 0.20 one isn't out yet, and [the old one](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/tag/v0.19.0) can't join 0.20 servers.

https://github.com/user-attachments/assets/2a20cbd5-db68-4633-98a3-e25c7aa699c1

The trailer was filmed in the game. There's also a [1080p60 file](https://github.com/ceserik/CombatSpaceProgram-Releases/releases/download/v0.19.0/CombatSpaceProgram-trailer.mp4), 138 MB.

## What the physics does to you

There is no top speed and nothing slows you down. If you burn towards somebody for ten seconds, you'll need about ten seconds of burning the other way to stop. You will probably find that out while flying past your first target. (X stops the ship for you.)

Fuel has mass and so does armour, so a ship with thick walls is a slow ship. Guns kick. Shells take time to arrive, which means you aim where the enemy is going to be. A shell that hits a wall digs in until it runs out of energy, and the hole stays there, so the next one through the same hole gets deeper.

![An enemy ship breaks apart in a burst of sparks](img/explosions.jpg)

You also can't see an enemy just because he exists. You need to be close enough to see him with your own eyes, or have him on radar, and a running engine shows up on radar from much further away. You can shut your reactor down and drift in dark, if you're patient.

Press V to look through your own hull. Green still works, red is gone.

![A ship seen through, two of its turrets shot at](img/damage.jpg)

To be fair, the shields are made up, and the engines are a lot better than anything NASA has.

## Building

![The Hangar, where ships are built](img/hangar.jpg)

There are only about a dozen kinds of parts, but you can stretch them to whatever size you want. The same gun part makes a 20 mm cannon or an 800 mm one. The smallest ship in the game is a fighter you can lose in a few seconds, the biggest is this thing, 1.4 km long:

![A battle-carrier 1.4 km long](img/carrier.jpg)

What stops you from putting fifty guns on a fighter is the reactor. It makes a fixed amount of power and everything on board wants some of it. You only meet ships with about as much reactor as yours, so nobody is going to bring the carrier to a fighter match.

You can go as far as designing the ammunition. This is a 20 mm round cut open, and you can pull on every part of it. More powder makes it faster, thinner walls leave more room for explosive but it won't get through much armour.

![A 20 mm round cut open on the workbench](img/rounds.jpg)

Rockets work the same way. If you'd rather just shoot something, there are ready-made ships in the menu, and ships other players have shared.

![A Skua and a Stiletto shooting at each other in front of Jupiter](img/duel.jpg)

## Game modes

The normal one is deathmatch between two teams. The first team to get three kills per player wins, so 18 kills in a 3 v 3. When you die you get a new ship after 5 seconds.

In Escort one team flies cargo ships to a jump gate 40 km away and the other team tries to stop them. The cargo ships are very hard to kill from the front. Get behind one and shoot into the exhaust.

You can play deathmatch offline against bots, join the official server, or host a game for friends from the menu. You don't need to set up port forwarding for that. Test flight is there too, for trying out a ship, or for shooting at it to see what happens.

## Installing

Unzip it and run it, there's no installer. The controls are in HOW-TO-PLAY.txt, and F1 shows them in the game.

Windows will probably complain that it doesn't know the program, because the game isn't signed. Click More info and then Run anyway.

On macOS, right-click the app the first time and choose Open. If it claims the app is damaged, run `xattr -cr` on it in Terminal.

If nothing happens on Linux, do `chmod +x CombatSpaceProgram.x86_64`.

Everyone in a match needs the same version of the game.

## Something broken?

[Open an issue](https://github.com/ceserik/CombatSpaceProgram-Releases/issues) and say which version you have and what system you're on. Ideas are welcome there too.

The source isn't public. The game uses Godot, .NET, LiteNetLib, the B612 font and star maps and photos from NASA, see [LICENSES.txt](LICENSES.txt).
