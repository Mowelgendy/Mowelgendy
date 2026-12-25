# Mohamed ElGendy

Computer Engineering student at the Egypt-Japan University of Science and Technology (E-JUST), graduating in 2028. I work on machine learning and computer vision, backend and testing, and embedded systems and robotics. I also founded and run two small businesses.

[LinkedIn](https://www.linkedin.com/in/mowelgendy)

## Experience

- **Information Technology Institute (ITI):** internship, Internet of Things (IoT) track
- **Triangle:** two-month internship, web and software engineering with AI track

## Projects

### [Traffic sign recognition, tested in CARLA](https://github.com/Mowelgendy/GTSRB-traffic-sign-recognition-with-CARLA)

[![The system driving in the CARLA simulator](https://raw.githubusercontent.com/Mowelgendy/GTSRB-traffic-sign-recognition-with-CARLA/HEAD/report/figures/demo/clear.jpg)](https://drive.google.com/file/d/1sJ7eqG6Bx4WYptDfKAabuXH7_9Qoc9n2/view)

<table>
  <tr>
    <td align="center" width="50%"><a href="https://drive.google.com/file/d/1sJ7eqG6Bx4WYptDfKAabuXH7_9Qoc9n2/view"><img src="https://raw.githubusercontent.com/Mowelgendy/GTSRB-traffic-sign-recognition-with-CARLA/HEAD/report/figures/demo/rain.jpg" alt="Speed limit 30 read in heavy rain" width="100%"></a><br><sub>Heavy rain</sub></td>
    <td align="center" width="50%"><a href="https://drive.google.com/file/d/1sJ7eqG6Bx4WYptDfKAabuXH7_9Qoc9n2/view"><img src="https://raw.githubusercontent.com/Mowelgendy/GTSRB-traffic-sign-recognition-with-CARLA/HEAD/report/figures/demo/night.jpg" alt="Speed limit 30 read at night" width="100%"></a><br><sub>Night</sub></td>
  </tr>
</table>

Finds traffic signs in a road camera picture, names them, and announces each one once.

- **99.5%** classifier accuracy on the GTSRB test set, with a network of 823k parameters
- **54.9% to 97.0%** of signs found and read in a simulated town no model had seen, before and after our CARLA training
- **62 FPS** on a laptop GPU

**My part:** team leader (3 people), classifier, integration and GPU training. `Python` `PyTorch` `YOLO11` `CARLA`

[Watch the demo (3:36)](https://drive.google.com/file/d/1sJ7eqG6Bx4WYptDfKAabuXH7_9Qoc9n2/view)

### RealOrAI: detecting AI-generated images

<table>
  <tr>
    <td align="center" width="50%"><a href="https://drive.google.com/file/d/1vW7uoWIkdjO83y61X4o22oa4h0o7SWAN/view"><img src="https://raw.githubusercontent.com/Mowelgendy/Mowelgendy/HEAD/images/realorai-demo-ai.jpg" alt="Demo: an AI-generated photo, verdict AI-generated" width="100%"></a><br><sub>AI-generated photo: 4 of 6 models say AI</sub></td>
    <td align="center" width="50%"><a href="https://drive.google.com/file/d/1vW7uoWIkdjO83y61X4o22oa4h0o7SWAN/view"><img src="https://raw.githubusercontent.com/Mowelgendy/Mowelgendy/HEAD/images/realorai-demo-real.jpg" alt="Demo: a real phone photo, verdict real" width="100%"></a><br><sub>Real phone photo: 5 of 6 models say real</sub></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/Mowelgendy/Mowelgendy/HEAD/images/realorai-robustness.png" alt="Accuracy of five detectors as images are compressed, resized and blurred" width="70%">

Takes an image and says whether it is real or AI-generated, with a confidence score and a heat-map. We compared four detectors and tested whether they survive the compression and resizing of messaging apps. Team of 4.

- **97.0%** accuracy on the CIFAKE test set with my CNN, trained from scratch (the original paper's best: 92.98%)
- **63.7% to 93.0%** after simulated messaging-app processing, once I trained it on degraded images too
- **What we learned:** on images from newer generators, every detector trained on CIFAKE dropped to near chance (AUC about 0.5). Retraining the same ResNet-18 on modern images raised it to 0.74, so the training data mattered more than the model

**My part:** the CNN from scratch, the robustness experiments and the fusion model. `Python` `PyTorch` `Computer vision`

[Watch the demo (2 min)](https://drive.google.com/file/d/1vW7uoWIkdjO83y61X4o22oa4h0o7SWAN/view)

### [E-JUST Guest Housing Booking System](https://github.com/NourAtef112/Hotel-Booking-System)

<table>
  <tr>
    <td align="center" width="50%"><a href="https://github.com/NourAtef112/Hotel-Booking-System"><img src="https://raw.githubusercontent.com/NourAtef112/Hotel-Booking-System/HEAD/docs/screenshots/home.png" alt="Booking site home page" width="100%"></a><br><sub>Booking site</sub></td>
    <td align="center" width="50%"><a href="https://github.com/NourAtef112/Hotel-Booking-System"><img src="https://raw.githubusercontent.com/NourAtef112/Hotel-Booking-System/HEAD/docs/screenshots/admin-housekeeping.png" alt="Admin dashboard, housekeeping board" width="100%"></a><br><sub>Admin dashboard</sub></td>
  </tr>
</table>

A web platform that replaces phone-based room reservations at my university, with online payment and an admin dashboard. Team of 5.

**My part:** the admin API and the testing: 20 Playwright end-to-end tests, Gherkin feature files, and a QA report that documented 8 bugs. `FastAPI` `PostgreSQL` `React` `Playwright`

### [Ardents Fantazy](https://github.com/Mowelgendy/Scout-Fantazy)

<table>
  <tr>
    <td align="center" width="33%"><a href="https://github.com/Mowelgendy/Scout-Fantazy"><img src="https://raw.githubusercontent.com/Mowelgendy/Scout-Fantazy/HEAD/docs/screenshots/02-round.png" alt="Ranking with podium" width="100%"></a><br><sub>Live ranking</sub></td>
    <td align="center" width="33%"><a href="https://github.com/Mowelgendy/Scout-Fantazy"><img src="https://raw.githubusercontent.com/Mowelgendy/Scout-Fantazy/HEAD/docs/screenshots/05-leader-give.png" alt="Leader gives points to several members" width="100%"></a><br><sub>Giving points</sub></td>
    <td align="center" width="33%"><a href="https://github.com/Mowelgendy/Scout-Fantazy"><img src="https://raw.githubusercontent.com/Mowelgendy/Scout-Fantazy/HEAD/docs/screenshots/13-leader-chefs.png" alt="Leaders page" width="100%"></a><br><sub>Managing leaders</sub></td>
  </tr>
</table>

<sub>Screenshots use made-up demo names.</sub>

A fantasy-league style points and attendance app for my scout group, used on phones in Arabic and English. Built and maintained by me, running entirely on free tiers.

**Inside:** three access levels enforced in the database with Row Level Security, live rankings, and PDF and CSV export. `JavaScript` `Supabase` `PostgreSQL` `Cloudflare Pages`

### [ChicFinder](https://github.com/yassinalamelden/ChicFinder)

<a href="https://github.com/yassinalamelden/ChicFinder"><img src="https://raw.githubusercontent.com/yassinalamelden/ChicFinder/HEAD/docs/images/results.png" alt="Matching clothes found for an uploaded photo" width="100%"></a>

Upload a photo of an outfit and find similar pieces from Egyptian brands. Team project; I worked on the frontend. `Python` `FastAPI` `FashionCLIP` `FAISS`

## Tools

| | |
|---|---|
| **Languages** | Python, C++, C, Java, JavaScript, SQL, AVR assembly |
| **AI** | Machine learning, deep learning, computer vision (PyTorch, YOLO, OpenCV) |
| **Web and data** | FastAPI, PostgreSQL, Supabase |
| **Testing** | Playwright, pytest, Gherkin |
| **Practices** | Software engineering, project management, prompt engineering, AI-assisted development |
| **Embedded and robotics** | Arduino, IoT, robotics, AVR (ATmega328P): timers, interrupts, ADC, UART, SPI |

## Beyond code

- **Founder and owner of two businesses:** GBooth, a photobooth business, and ElGendy Market
- **Competitions:** 84th nationally in ECPC 2025 (competitive programming), and top 10 in RoboCup Junior in middle school
- **Furniture design:** some background and hands-on design work
- **Scout leader:** which is where Ardents Fantazy came from
- **Languages:** Arabic, English and French (DELF B2)
