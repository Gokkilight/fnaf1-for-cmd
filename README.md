# FNaF 1 – Text-Based Edition

A single-player, text-based take on *Five Nights at Freddy's 1* that runs in your terminal. You are the night guard. Survive from 12 AM to 6 AM, six nights in a row, while Freddy, Bonnie, Chica and Foxy try to get to you.

## Requirements

- Python 3.6 or newer
- Nothing else to install (standard library only)

## Running the game

Open a terminal in the game's folder and run:

```
python fnaf.py
```

On macOS and Linux you may need `python3` instead of `python`.

## Goal

Reach **6 AM** without being killed. One in-game hour lasts 90 real seconds, so a night takes about **9 minutes**. Beat all six nights to win the game.

Night 1 is very quiet until around 4 AM, so use it to learn the controls.

## Commands

Type commands at the `Command:` prompt. They aren't case-sensitive.

| Command | What it does |
|---|---|
| `close door left` / `close door right` | Closes a door |
| `open door left` / `open door right` | Opens a door |
| `light left` / `light right` | Checks the doorway for Bonnie (left) or Chica (right) |
| `camera open` | Raises the monitor and switches to camera mode |
| `battery` | Shows how much power is left |
| `time` | Shows the in-game time (midnight is shown as `00:00 AM`) |

### Camera mode

After `camera open` you get a `Camera:` prompt.

- Type a camera name to look at that room: `1A`, `1B`, `1C`, `2A`, `2B`, `3`, `4A`, `4B`, `5`, `6` or `7`. You're told who is there, or that the room is empty.
- Type `close` to put the monitor away.

Doors, lights, `battery` and `time` can't be used while the monitor is up.

Your left door is approached through `2A`, `2B` and `3`. Your right door is approached through `4A` and `4B`.

## Power

You start each night with 100% power. It drains all the time, and faster when you:

- keep a door closed,
- keep the monitor up,
- check the lights (a small amount each time).

From Night 2 on you also lose extra power every in-game hour, and the amount generally grows on later nights. Keeping both doors closed all night will leave you without power well before 6 AM.

If the power hits 0%, both doors open, the monitor shuts off and every command just tells you there's no power. Bonnie, Chica and Foxy can still get you, and so can Freddy if he's already inside. All you can do is hold on until 6 AM.

## The animatronics

All four get more active on later nights, and Bonnie, Chica and Foxy become more aggressive at 4 AM. Freddy, Bonnie and Chica can't leave a room while you're watching it on camera, but keeping the monitor up costs power.

- **Bonnie** comes for your **left door**. Check with `light left`. If he's there, close the door and he retreats.
- **Chica** comes for your **right door**. Check with `light right` and close the door the same way.
- **Foxy** starts in `1C` and only advances while your monitor is down. When `1C` is empty, he's about to charge down the left hallway: within about 25 seconds, or at once if you look at `2A`. Once he charges you have less than two seconds to get the **left door** closed.
- **Freddy** stalks the right side. He can only get into your office if he's at the end of the right hallway (`4B`), the **right door is not closed** and your monitor is up on a camera other than `4B`. Once he's inside he disappears from every camera, and he can attack at any moment while your monitor is down.

### Jammed doors

If Bonnie or Chica stands at an **open** door, they can jam it. Jams are **not announced**: you only find out when you try to use the door and are told it's jammed. A jammed door stays stuck open, and **using the cameras while a door is jammed is fatal**.

## When the night ends

The game can't interrupt the prompt, so when the night ends (6 AM, or you were killed) you won't see anything until you press Enter. After that the result can take a few seconds to appear.

- **You survived:** you're asked whether to go on to the next night.
- **You were killed:** the game tells you who got you and asks whether to restart the night.
- **You beat Night 6:** you win the game and can start over from Night 1.

At every `(y/n)` question, type exactly `y` to continue. Anything else ends the game.

## Tips

- Check both lights regularly. Jams are silent.
- Watching a room freezes Freddy, Bonnie or Chica while they're in it, but keep it short to save power.
- If a door jams, stay off the cameras for the rest of the night.
- If Freddy isn't on any camera, he's in your office.
- Check `battery` and `time` now and then to pace your power.
