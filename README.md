# Vigil
Vigil is a high-performance, low-distraction e-paper display with zero cloud dependencies. It has a full onboard computer running embedded Linux (VigilOS), a 10.3-inch display capable of 16 shades of greyscale, and it comes with a rustic wood frame option.

<img width="1672" height="941" alt="Image" src="https://github.com/user-attachments/assets/1b11fc80-3af1-4f67-9e1e-ee3f6e9dd5ba" />

<a id="coming-soon"></a>
# VigilOS — Coming soon, starting with the emulator.
VigilOS is the brain behind your Vigil display, and we are soon going to be releasing a VM here that serves a simulation of the experience of running VigilOS on an actual Vigil Stele. VigilOS connects to your tools, pulls live data, and renders everything cleanly on e-ink — all locally, with no cloud dependencies and no remote servers that can go down. We are preparing to release our first public version: VigilOS Schönfinkel (beta), very soon, so check back!

# How it works
VigilOS is a minimalist embedded Linux operating system whose operation centers around the following Docker containers, managed by Docker Compose:
<a id="phdps"></a>
* **phdps**; short for Pheidippides. It runs lambda functions (as in local and ephemeral, not AWS) and it is named after the 5th-century-BC Athenian running courier who was the central figure in the story that inspired the marathon race. Get it? Because he ran and it runs lambda functions? Ah? Anyway. These lambda functions can be invoked from Activepieces workflows or by user-added Docker images that have been given permission (granted per lambda). phdps can also be configured to provide tools to AI agents whether local on Ollama or remote (e.g., controlling your Vigil from an AI-powered Telegram bot).
<a id="activepieces"></a>
* **Activepieces**; the central hub for receiving data into the system for rendering and running workflows. Essentially the backbone of VigilOS. It can run event-driven automations, the most important of which is packaging data and sending it to the next extension, which is...
<a id="inkpost"></a>
* **Inkpost**; renders incoming data through Liquid HTML templates into crisp e-ink-ready frames using our fully self-contained CSS framework. It also serves a dual purpose as the web UI for settings etc., because duplicating rendering tools on embedded Linux is dumb. Settings and plugin configurations are written to Store.
<a id="ollama"></a>
* **Ollama**; we included Ollama to enforce a standard contract for using local AI, but a raw RK3566 is not powerful enough to run that many useful AI workflows. An M.2 AI accelerator (PCIe Gen2 x1) will need to be plugged into the M.2 slot to use it effectively, but Ollama *can* do some basic things without the accelerator, just with smaller, quantised models.
<a id="store"></a>
* **Store**; a lightweight service over a single SQLite file — one volume, no database server, trivial backups. For settings, configuration, and other such cruft.
<a id="hardware"></a>
* **Hardware**; a service that interfaces with the hardware, passing button presses to Activepieces or phdps, and passing images to the physical screen. An alternate version exists for the VM, where there is a web interface with clickable buttons and a simulated e-ink screen.
<a id="manager"></a>
* **Extensions Manager**; a service responsible for setting up and tearing down extensions, automations, and Docker images to reflect the user preferences in Store.

⭐ Star to follow along or check us out at [VigilHQ.io](https://vigilhq.io).

<img width="590" height="739" alt="Image" src="https://github.com/user-attachments/assets/427652b4-4150-4a6e-bc96-876e64585d0e" />
