<div align="center">

# Smart Nautical Club — Qt Desktop App with Face Detection & Arduino

C++ / Qt desktop application to run a nautical club: members, staff, subscriptions, events, training sessions and equipment. It adds OpenCV face detection from the camera and Arduino hardware integration over a serial port.

<img src="https://img.shields.io/badge/ESPRIT-Team_project-14B8A6?style=flat-square" alt="ESPRIT · Team project"> <img src="https://img.shields.io/badge/C%2B%2B-0B2233?style=flat-square&logo=cplusplus&logoColor=5EEAD4" alt="C++"> <img src="https://img.shields.io/badge/Qt-0B2233?style=flat-square&logo=qt&logoColor=5EEAD4" alt="Qt"> <img src="https://img.shields.io/badge/OpenCV-0B2233?style=flat-square&logo=opencv&logoColor=5EEAD4" alt="OpenCV"> <img src="https://img.shields.io/badge/Arduino-0B2233?style=flat-square&logo=arduino&logoColor=5EEAD4" alt="Arduino">

[Demo](#-demo) · [My part](#my-part-stock-management) · [Modules](#modules) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally)

</div>

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

## 🎬 Demo

| Login | Main menu |
|---|---|
| <img src="docs/screenshots/login.jpg" alt="Login"> | <img src="docs/screenshots/menu.jpg" alt="Main menu"> |
| **Add an employee** | **Employee list** |
| <img src="docs/screenshots/add-employee.jpg" alt="Add an employee"> | <img src="docs/screenshots/employee-list.jpg" alt="Employee list"> |

ESPRIT team project.

## My part: stock management

I built the equipment and stock module (*gestion du stock*), in `gestion_equipement_f/`.

- Add, edit, delete, search and sort equipment, with input validation
- Track quantity, condition, availability, price and supplier
- Record a member's purchase: the stock is updated and a PDF invoice is generated
- Alert when an item runs out of stock
- Quantity chart with Qt Charts, and QR code generation

## Modules

- **Members** — registration, profiles, PDF export
- **Employees** — staff records
- **Subscriptions** — plans and tracking
- **Events** — scheduling and PDF export
- **Training** — sessions and history
- **Equipment** — inventory of boats and gear
- **Computer vision** — camera capture with Haar-cascade face detection (`camera.cpp`)
- **Hardware** — Arduino integration over serial (`Arduino/`)
- Statistics charts, search and sorting

## Tech stack

C++ · Qt (Widgets, SQL, Charts, Multimedia, SerialPort, PrintSupport) · OpenCV · Arduino · ODBC database

## Run it locally

1. Create an ODBC data source for the project database and set its name and credentials in `connection.cpp`.
2. Open `gestion_employe.pro` in Qt Creator, with OpenCV installed and linked.
3. Build and run. Connect the Arduino board on its serial port for the hardware features.

> The database script is not included in this repository.

<p align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=0:06131F,50:14B8A6,100:34D399&height=3&section=header" width="100%" alt=""></p>

<div align="center">

**Mohamed Yassine Abidi** — Data Science & AI Engineering student at ESPRIT

<a href="https://github.com/Yacineeeen"><img src="https://img.shields.io/badge/More_projects-0B2233?style=for-the-badge&logo=github&logoColor=5EEAD4" alt="More projects"></a>
<a href="https://www.linkedin.com/in/mohamed-yassine-abidi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

</div>
