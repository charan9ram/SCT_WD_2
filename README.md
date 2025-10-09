# SCT_WD_2
stopwatch webapplication
A stopwatch web application is a browser-based digital timer designed to measure elapsed time accurately. It allows users to start, pause, reset, and record lap times — making it useful for experiments, sports timing, or productivity tracking
⚙️ Working Principle
The stopwatch works by continuously calculating the difference between the current system time and the start time using JavaScript’s Date.now() function.
This difference (elapsed time) is updated on the screen at short intervals (e.g., every 10 milliseconds) using the setInterval() method.
When the user:
Starts → The start time is recorded, and the timer begins updating the display.
Pauses → The current elapsed time is stored, and the timer stops updating.
Resumes → The stopwatch continues counting from the paused time.
Resets → The elapsed time is cleared and set back to zero.
Records a Lap → The current time is captured and added to a list of lap times
🧩 Main Components
1. HTML (Structure)
Defines the layout of the stopwatch: display area, control buttons, and lap list.
2. CSS (Style)
Enhances the visual appearance with colors, spacing, alignment, and button styles.
3. JavaScript (Logic)
Implements the stopwatch functionality, including time calculation, event handling, and real-time display updates.
🔄 Advantages
Easy to use and fully interactive
Portable — runs in any web browser
Accurate and efficient timing
Can record multiple lap intervals
🧮 Applications
Sports or fitness time tracking
Task or productivity monitoring
Experiments requiring time measurement
Educational demonstrations of time-based events
