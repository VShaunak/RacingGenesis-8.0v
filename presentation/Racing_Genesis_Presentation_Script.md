# Racing Genesis — Audience-Friendly Presentation Script

**Course:** CS 549: AI for Visual Computing — Rutgers University  
**Speaking Time:** ~3 minutes 15 seconds

> *Speaker Tip: Speak naturally and conversationally—bracketed notes like `[PAUSE]` or `[SHOW SLIDE]` are pacing cues.*

---

## Slide 1: Welcome to Racing Genesis (~35 seconds  |  0:00 – 0:35)

Hi everyone! Today I'm excited to share Racing Genesis—our final project for CS 549 here at Rutgers.

Think of Racing Genesis as a full 3D Formula 1 racing game that runs right inside your web browser. There's nothing to download or install—and everything you see, from the track and the car to the cheering crowd and engine sound, is built live in code.

[PAUSE — point to the 3 steps on the right]

The experience is super simple: first you pick whether you want to drive yourself or watch our AI driver, then the five red F1 lights count you down to launch, and at the finish line you get a full breakdown of your lap times and top speed.

---

## Slide 2: Creating a Living 3D Racetrack (~45 seconds  |  0:35 – 1:20)

Let's start with how the world is built.

Instead of giving players just one static map, we built a track generator that can create any circuit on demand. You can load five famous F1 tracks—like Monza, Monaco, or Spa—generate a brand-new random track, or stretch the circuit anywhere from 1 kilometer all the way up to 10 kilometers.

[SHOW SLIDE — highlight 'Shape Corners Live in 3D']

Even cooler, you can turn on 3D edit dots and drag any corner with your mouse to reshape the road live. As the track changes, the game automatically places curbs, gravel traps, grandstands with spectators, and trees around it—and every single tree and grandstand is solid, so if you crash off-track, your car stops right there.

---

## Slide 3: Driving Physics, Smart AI & Sound (~45 seconds  |  1:20 – 2:05)

Once the track is ready, you have two ways to race.

If you drive yourself using W, A, S, and D, the car feels quick and responsive—it can reach 228 miles per hour, the front wheels and cockpit steering wheel turn together in sync, and if you slip onto the grass, you slow down smoothly instead of getting stuck.

Or, you can switch to AI Autopilot. Our AI looks ahead down the road, spots sharp turns before it reaches them, brakes at the right moment, and accelerates out of the corner—while lighting up live braking alerts on screen.

You can also switch between five camera views—including Cockpit, Helicopter, and a 2D Map—hear live V8 engine audio generated in your browser, and download your race data as a CSV file.

---

## Slide 4: What Players Told Us (And How We Fixed It) (~40 seconds  |  2:05 – 2:45)

Before our final release, we asked nine classmates to play the game and tell us honestly what worked and what felt confusing.

Every single player knew the goal right away, and they rated the controls an average of 8.8 out of 10. More importantly, they gave us five great suggestions that we fixed right away:
• First, one tester had a blank 3D screen in a cloud browser, so we added an automatic warning with a one-click Switch to Map button.
• Second, players wanted a quick explanation before starting, so we added a simple welcome screen showing laps, mode choice, and keys.
• Third, we tucked the Track Editor away by default so the screen feels clean.
• Fourth, we added a clear status badge—READY, RACING, PAUSED—and made sure Resume picks up right where you left off.
• And fifth, we moved the zoom buttons right below the camera bar with helpful hints.

---

## Slide 5: What We Learned & Live Demo Tour (~30 seconds  |  2:45 – 3:15)

To wrap up, this project taught us a lot. Getting 3D steering, camera angles, and solid crash physics to all feel smooth at 90 frames per second took plenty of testing. AI coding tools helped us build fast, but testing everything ourselves was what caught subtle bugs—like flipped steering directions or pause-menu hiccups.

Next, in our live demo video, we'll show you the welcome screen, watch the AI tackle corners across different cameras, take the wheel ourselves in Manual mode, reshape a track live in 3D, and export our race telemetry. Thanks so much for watching!

---
