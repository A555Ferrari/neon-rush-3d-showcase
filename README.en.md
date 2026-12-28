# Neon Rush 3D

[Deutsch](README.md) | **English**

![Race on the coast road, snowy mountains in the background](bilder/rennen.jpg)

An open-world racing game on an island of its own. It started as a small browser game in a single HTML file. Then I wanted real 3D and started over in Godot in November 2026. All pictures and videos here come straight from the game, which is in German.

## In motion

A click on a picture starts the full video with sound.

| | |
|---|---|
| [![Race on the coast road](bilder/rennen.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/rennen.mp4) | [![Chase at night with a roadblock](bilder/verfolgung.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/verfolgung.mp4) |
| **Coast race:** from fifth to third place | **Chase:** right through the roadblock |
| [![Drift on the mountain pass](bilder/drift.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/drift.mp4) | [![Driving through rain and snow](bilder/wetter.webp)](https://a555ferrari.github.io/neon-rush-3d-showcase/videos/wetter.mp4) |
| **Drift** on the mountain pass | **Weather:** rain below, snow up in the mountains |

## The island

![Map of the island with roads, towns, races and petrol stations](bilder/karte.jpg)

Around 11 × 8 km with about 180 km of road: two towns, three villages, a coast road, a motorway without a speed limit, mountains with snow, lakes, forest and dunes. A 2.2 km tunnel runs right through the glacier.

I didn't draw any of it. Python scripts calculate the coast, mountains and rivers and then lay the whole road network into it, with bridges and junctions.

## What you can do

| | |
|---|---|
| ![Garage with colours and paint types](bilder/garage.jpg) | ![Overview of the races](bilder/rennliste.jpg) |
| **16 cars**, each with its own engine sound. Paint, rims, suspension and power can be changed. | **Races, rally, drift and drag**, against computer opponents or against your own best time as a ghost car. |
| ![Chase at night with a helicopter](bilder/polizei.jpg) | ![Speed camera in town: 191 instead of 80 km/h](bilder/stadt.jpg) |
| **Police** in four levels, with roadblocks and a helicopter. In the tunnel it can't see you. | **Speed cameras** exist too. Here it was 191 instead of 80. |
| ![Junction with traffic lights and yellow zebra crossings](bilder/kreuzung.jpg) | ![Driving on the beach](bilder/strand.jpg) |
| **Traffic with rules:** it indicates, waits at traffic lights and honks when you are in the way. Around 900 signs based on Swiss ones. | **Off the road** it goes on: a beach track around the island, gravel roads and dunes. |

On top of that day and night, rain and thunderstorms (which turn to snow in the mountains), petrol stations with a workshop, and cows that move out of the way. You can switch between arcade and simulation handling.

## What's new

- **Controller:** the whole menu now works without a keyboard. Before, a short stick movement jumped 79 steps in a test, now it is exactly one.
- **Updates by itself:** the game fetches new versions at startup. The first update was 0.4 MB instead of almost 2 GB.
- **Ten Easter eggs** are hidden on the island. Find them all and you get credits. I'm not telling you where they are.

The update was the hardest part, because it must not break anything even after an interruption, a wrong file or a crash. In a test a download got stuck halfway and froze the whole game. Now it gives up after 15 seconds and starts normally.

## What's behind it technically

**The engines are not recordings.** A small C program calculates the sound of each car.

**The game checks itself.** One test run drives along all road ends and ramps, measures the height every 25 cm and reports every step. Another one checks every traffic sign: is it in the right place, can you see it? A third one switches cars, weather and places in the game and looks for crashes.

**It adapts.** If the graphics card can't keep up the frame rate, the game renders the picture smaller until it runs smoothly again.

Tech: Godot 4.7, GDScript, Blender, Python and C. Runs on Mac and Windows, with keyboard or controller.

## From the first start until today

There were 25 versions in just under five weeks.

| Version | Date | What was added |
|---|---|---|
| **1.0** | 23 Nov 2026 | First version you could drive |
| 1.1 | 23 Nov | Police, weather, damage and tuning |
| 1.2 | 23 Nov | Large map, sea, more realistic town |
| 1.4 | 23 Nov | Race track and rally |
| 1.5, 1.6 | 23 Nov | Drift track, five new cars, lap times |
| 1.7 | 23 Dec | Tracks and junctions repaired, starts twice as fast |
| 1.8 | 23 Dec | Drifting, arcade and simulation drive differently |
| 1.9, 1.9.1 | 23 Dec | Computer opponents, drift scoring, much smoother |
| **2.0** | 23 Dec | 30 new roads, traffic takes turns |
| 2.1, 2.1.1 | 23 Dec | Completely new island with a motorway and two towns |
| 2.2 | 23 Dec | Beach track around the island, new engine sounds |
| 2.3 | 24 Dec | 28 junctions rebuilt, all cars checked |
| 2.4 | 24 Dec | Wider roads, motorway entries, signposts |
| 2.5 | 24 Dec | Navigation, ghost car, drag races, thunderstorms and snow |
| 2.6 | 24 Dec | 900 Swiss traffic signs and speed limits |
| 2.7 | 24 Dec | Petrol stations, glacier tunnel, pedestrians, roadworks |
| 2.8, 2.8.1 | 24 Dec | Traffic lights, new animals, statistics, river mouths |
| 2.8.2 | 24 Dec | Fixed a crash after changing cars |
| **2.9** | 25 Dec | Stutters fixed, new map and menu |
| 2.9.1 | 27 Dec | Menu with controller, fullscreen, updates by itself |
| 2.9.2 | 27 Dec | Ten Easter eggs with credits |

## Built with Claude

Claude (Anthropic) wrote most of the code. Surprisingly little of it came from me. It still cost me just as much effort and time.

## Why is there no code here?

I got the car models from the internet, and their licence is unclear. Driving them privately is one thing, distributing them is another. So the game stays with me for now. For the next project I'll look at the licence **first**.

Textures and sky come from [Poly Haven](https://polyhaven.com) (CC0). The car brands belong to their manufacturers, this is a private fan project.

Questions? Feel free to open an [issue](../../issues).
