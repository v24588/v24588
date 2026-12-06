# Santosh Yerramsetty

**Robotics, Automation & Computer Vision**

I build computer vision that runs on real warehouse floors, not just in notebooks: real-time counting, label checks and pallet verification on live 3PL kitting lines.

### Live in production
- **Ticker:** counts finished goods off the line, about 100,000 units a day, streamed live into our WMS against the expected KPI so supervisors catch a drifting line while there is still shift left
- **Box Scan:** reads what the box label claims and checks it against the job
- **Last Look:** checks what is on the outbound pallet against the system before the trailer leaves. Match, it releases. Mismatch, it holds.
- Multi-camera object tracking across production lines
- Edge monitoring on Raspberry Pi for conveyor uptime

### Next on the roadmap
- **First Look:** inbound dock pallet check, dock door to staging, with L x W x H and damage logging
- **Double Take:** right components in the right kit
- **Heat Check:** people flow and dwell time, no identity kept
- Vision-guided robot picks and robotic box labeling

### What the floor taught me
- The hardest part was never the model. It is where the camera goes and what you change so it can see.
- A general model gets you started in an afternoon. Your own floor data makes it reliable: every miss becomes a training example.
- Start where a person could check the answer. A count, a label, a kit: right or wrong.

### Floor Notes
Field notes on quality, automation and vision from Productiv's warehouse floors.
- Type "Carton." The Camera Finds Every One. (Nov 2026)
- Next: Weekend Automation: A Conveyor for Drone Assembly

**Stack:** Python, YOLO, OpenCV, SAM 3, Roboflow, Raspberry Pi

Most production code is private (client work). The pinned repos are sanitized demos.

[Connect on LinkedIn](https://www.linkedin.com/in/santosh08262019/)
