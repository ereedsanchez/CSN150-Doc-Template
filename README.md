# CSN 150 Lab: [Lab title]
 
**Student:** [Name or GitHub username]
**Date:** [Date finished]
**Code concept for this lab:** [Set by the professor, e.g. functions and parameters]
**Security question for this lab:** [Set by the professor, e.g. who can open the camera page?]
 
> Gray boxes like this one are instructions. Delete each one after you fill in its section.
>
> **The test for this README:** a classmate should be able to rebuild your project using only this page.
 
## Purpose
 
> In 1–3 sentences: what does this project do, and what were you trying to learn?
 
## Equipment
 
> List everything you used, including the exact board name and your computer's operating system.
 
- [ESP32-CAM with USB programmer board](https://www.amazon.com/dp/B08P2578LV)
- [Micro USB **data** cable](https://www.amazon.com/dp/B0711PVX6Z) (a charge-only cable will not upload code)
- Computer running:
 
## Software and Versions
 
> Versions matter. Code that works on one version may not compile on another.
 
| Software | Version |
|---|---|
| Arduino IDE | |
| ESP32 board package (Espressif) | |
| Board selected in Arduino IDE | |
 
## Links to Documentation and Tools
 
> List every tutorial, video, and page you used. Say in a few words what each one helped with.
 
- [Title](URL): what it helped with
 
## Steps I Followed
 
> Number each step as you do it, not from memory at the end. Include the settings you chose, the port, and what you saw when it worked.
 
1.
2.
3.
 
## The Code
 
> Put your sketch in this repository and link to it here. Commit at least three times: the original example, your changes, and the finished version. Write messages that say what changed, such as "Switch from WiFi.begin to softAP".
 
**Sketch:** [filename.ino](filename.ino)
 
**What I changed from the original:**
 
| Original line | My line | Why I changed it |
|---|---|---|
| | | |
 
> **Never push a real password to GitHub.** Keep your network name and password in a separate file called `secrets.h`, and add `secrets.h` to a file called `.gitignore` before your first commit. Deleting a password later does not remove it from the commit history.
 
## Code Concept
 
> Explain this lab's concept in your own words, using a line from your own sketch as the example. Write this part without AI.
 
**The concept:**
 
**Where it appears in my code:**
 
```cpp
// Paste the 1–5 lines that show it
```
 
**What happens if I change it:** (try it, then describe the result)
 
## Evidence
 
> Add images by dragging them into the GitHub editor. Cover any passwords, and do not show people's faces or your neighbors' network names.
 
**Photo of my setup:**
 
**Serial Monitor output:**
 
```text
Paste the important lines here
```
 
**Screenshot of it working:**
 
## Security Check
 
> Only scan or test your own device, or a partner's device with their permission.
 
1. **Who can connect to this device, and how?**
2. **What could they see or control once connected?**
3. **What is its biggest weakness?**
4. **What did I change to make it safer, and how did I test that it worked?**
5. **What is still not protected?**
 
## AI Log
 
> Using AI is fine. Hiding it, or trusting it without checking, is not. Log each time it affected your work. If you used none, write "None". Never paste passwords into an AI tool.
 
| Tool | What I asked | What it told me | Was it right? | How I checked |
|---|---|---|---|---|
| | | | | |
 
## Problems and Solutions
 
> Record every error, including fixes that failed. "It eventually worked" is not a solution. Say exactly what fixed it. If you never solved it, say what you tried.
 
### Example (delete this)
 
- **Symptom:** The sketch would not upload, and no port appeared in Arduino IDE.
- **What I tried:** A different USB cable and a different USB port. Neither worked.
- **Cause:** My computer did not have the driver for the board's USB chip.
- **Fix:** I installed the CH340 driver using [SparkFun's guide](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/drivers-if-you-need-them) and restarted Arduino IDE. The port appeared.
 
### Problem 1
 
- **Symptom:** (paste the exact error message)
- **What I tried:**
- **Cause:**
- **Fix:**
 
## Final Report
 
> Write 1–2 paragraphs. What did you build, what do you understand now that you did not before, and what would you do next?
 
## Before You Submit
 
- [ ] A classmate followed this README and got it working. Classmate:
- [ ] My sketch is in the repository, with at least three commits
- [ ] There are no real passwords in my code, screenshots, or commit history
- [ ] My AI log is filled in
- [ ] Every problem has an exact fix, or a list of what I tried
- [ ] I deleted all the gray instruction boxes
 
