# Smart Nautical Club — Qt Desktop App with Face Detection & Arduino

C++ / Qt desktop application to run a nautical club: members, staff, subscriptions, events, training sessions and equipment. It adds OpenCV face detection from the camera and Arduino hardware integration over a serial port.

> ESPRIT team project. ✏️ **To fill in:** the year, your role and the modules you built.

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

> ✏️ **To fill in:** the database script and 2–3 screenshots.

## Author

**Mohamed Yassine Abidi** — [GitHub](https://github.com/Yacineeeen) · [LinkedIn](https://www.linkedin.com/in/mohamed-yassine-abidi/)
