# Winlocker

A screen-locker simulator built with Tkinter. I wrote it as a study project to see
what a ransomware screen is made of — the part that demands a "ransom" before you
can use the machine again.

![Winlocker](screenshot.png)

> Don't run it on your main machine. It asks for admin rights, disables Task Manager,
> writes itself into autostart and hooks the keyboard. Use a VM.

## What happens on start

1. Without admin rights the script relaunches itself through `ShellExecuteW` with
   `runas` and shows the UAC prompt.
2. It writes to the registry: `DisableTaskMgr = 1` under
   `HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System`, and a
   `SystemBlocker` value under `...\CurrentVersion\Run`.
3. `keyboard.hook(..., suppress=True)` lets through only digits, Backspace and Enter.
4. A fullscreen window opens: blinking title, a math problem, live CPU/RAM load,
   a 10 minute timer.
5. The answer is compared with `current_answer`. On success the window closes, the
   registry is restored and the hook is removed.

The problem is generated on every run: `a + b` or `a - b`, numbers from 10 to 99.
For subtraction the numbers are swapped so the answer is never negative — minus is
blocked, you couldn't type it anyway.

## If something goes wrong

`Ctrl+Alt+Del` is not intercepted, it's a system combination, so there is always
a way out:

1. `Ctrl+Alt+Del` → Sign out.
2. Sign back in and run in PowerShell:

       Remove-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Policies\System" -Name DisableTaskMgr -ErrorAction SilentlyContinue
       Remove-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" -Name SystemBlocker -ErrorAction SilentlyContinue

Normally you don't need this: settings are restored on a clean exit, and the cleanup
sits in `finally`, so it also runs if the window crashes.

## Run

    git clone https://github.com/ZzZ202ke/Winlocker
    cd Winlocker
    pip install -r requirements.txt
    python main.py

Windows and Python 3.8+. `sound.mp3` is loaded from the script folder; if the file
is missing there is simply no sound.

## License

MIT. It's a study project and it doesn't delete anything — the "data loss" is only
on screen.
