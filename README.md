Air Drawing Application using Hand Gestures and Speech Recognition
Overview

The Air Drawing Application is a computer vision-based project that enables users to draw on a virtual canvas using hand gestures captured through a webcam. It integrates real-time hand tracking and speech recognition to provide a touchless and interactive drawing experience.

Features
- Draw in air using hand gestures
- Multiple drawing colors and tools
- Real-time hand tracking using MediaPipe
- Voice commands for actions such as clear screen or change color
- Webcam-based interaction using OpenCV
- Smooth real-time performance
- Simple and user-friendly interface

Tech Stack
- Python
- OpenCV – Image processing and webcam handling
- MediaPipe – Hand detection and tracking
- SpeechRecognition – Voice command processing
- NumPy – Array and mathematical operations

Project Structure
Air-Drawing-App/
│── app.py                # Main application file
│── requirements.txt      # Dependencies
│── README.md             # Project documentation
│── assets/               # Images / icons (optional)

Installation
1. Clone the repository:
- git clone https://github.com/your-username/air-drawing-app.git
- cd air-drawing-app
2. Create a virtual environment (optional but recommended):
- python -m venv venv
- venv\Scripts\activate      # On Windows
3. Install dependencies:
- pip install -r requirements.txt

Usage
1. Run the application:
python app.py
- Use your index finger to draw on the screen
- Use predefined gestures to switch tools or colors
- Use voice commands to control actions such as clearing the canvas

Limitations
- Performance depends on lighting and background conditions
- Limited predefined gesture set
- Speech recognition may not perform well in noisy environments
- Requires a system with moderate processing power for smooth performance

Future Enhancements
- Custom gesture training support
- Multi-user interaction
- Improved speech recognition accuracy
- Mobile or web-based version
- Integration with cloud storage for saving drawings
- Contributing

Contributions are welcome. You can fork the repository, create a new branch, and submit a pull request.

License:
This project is open-source and available under the MIT License.
