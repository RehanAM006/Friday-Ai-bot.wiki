<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🤖 Friday AI Robot</h1><p><strong>Friday</strong> is a voice-controlled personal assistant and physical robot built using <strong>Python, Arduino-compatible hardware, speech recognition, computer vision, and serial communication</strong>.</p><p>The project combines a desktop-based voice assistant with a physical robotic body. Spoken commands are captured on the computer, interpreted by Python, and then routed either to software functions running on the PC or to the robot's microcontroller through a serial connection.</p><p>Friday can speak, recognize voice commands, interact with desktop applications and online services, capture images through a webcam, and perform physical movements through its robotic hardware.</p><hr><h1>1. Project Overview</h1><p>Friday consists of two major systems:</p><h3>🧠 Software Assistant</h3><p>The Python application acts as the main control system.</p><p>It handles:</p><ul><li><p>Voice recognition</p></li><li><p>Text-to-speech</p></li><li><p>Desktop commands</p></li><li><p>Internet-based functions</p></li><li><p>Date and time functions</p></li><li><p>Camera interaction</p></li><li><p>WhatsApp messaging</p></li><li><p>Weather functionality</p></li><li><p>Command interpretation</p></li><li><p>Communication with the physical robot</p></li></ul><h3>🤖 Physical Robot</h3><p>The physical robot is controlled by a microcontroller running the <code inline="">Friday.ino</code> firmware.</p><p>Python communicates with the controller over a serial connection. Recognized physical commands are converted into single-character instructions and transmitted to the robot.</p><p>This allows a spoken command to ultimately produce a physical movement.</p><hr><h1>2. System Architecture</h1><pre><code class="language-text">                         USER
                           │
                           │ Voice
                           ▼
                    ┌──────────────┐
                    │  Microphone  │
                    └──────┬───────┘
                           │
                           ▼
                 ┌───────────────────┐
                 │ Speech Recognition│
                 │      Python       │
                 └─────────┬─────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │   main.py   │
                    │ Coordinator │
                    └──────┬──────┘
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
       ┌─────────────┐           ┌─────────────┐
       │   desk.py   │           │ physical.py │
       │ PC Commands │           │Robot Control│
       └──────┬──────┘           └──────┬──────┘
              │                         │
              ▼                         ▼
     ┌─────────────────┐        ┌─────────────────┐
     │ Desktop / Web   │        │ Serial / USB    │
     │ Camera / Online │        │ 9600 baud       │
     │ Services        │        └────────┬────────┘
     └─────────────────┘                 │
                                         ▼
                                ┌─────────────────┐
                                │ Microcontroller │
                                │   Friday.ino    │
                                └────────┬────────┘
                                         │
                                         ▼
                                  Motors / Servos
                                  Physical Robot
</code></pre><p>The architecture deliberately separates <strong>desktop actions</strong> from <strong>physical actions</strong>, making it easier to expand either side without putting all command handling into a single file.</p><hr><h1>3. How Friday Works</h1><p>When Friday starts, <code inline="">main.py</code> initializes the assistant and calls the greeting system.</p><p>The assistant then continuously listens for commands.</p><pre><code class="language-text">Start Friday
     │
     ▼
Initialize Configuration
     │
     ▼
Connect to Robot
     │
     ▼
Greeting
     │
     ▼
Listen for Voice
     │
     ▼
Google Speech Recognition
     │
     ▼
Convert Speech → Text
     │
     ▼
Process Command
     │
     ├───────────────┐
     ▼               ▼
Desktop Command   Physical Command
     │               │
     ▼               ▼
PC/Web Action    Serial Command
                     │
                     ▼
                 Robot Moves
</code></pre><p>The main loop calls both the desktop-command handler and physical-command handler after successfully recognizing speech.</p><hr><h1>4. Voice Recognition</h1><p>Friday uses Python's <code inline="">speech_recognition</code> library to capture commands from the microphone.</p><p>The recognition pipeline is approximately:</p><pre><code class="language-text">Microphone
    ↓
SpeechRecognition
    ↓
Google Speech Recognition
    ↓
English (en-US)
    ↓
Lowercase text command
    ↓
Command handlers
</code></pre><p>The current configuration uses:</p><ul><li><p>Pause threshold: <code inline="">0.5</code></p></li><li><p>Energy threshold: <code inline="">1000</code></p></li><li><p>Recognition language: <code inline="">en-US</code></p></li></ul><p>If speech cannot be understood, the command is ignored and Friday returns to listening.</p><hr><h1>5. Text-to-Speech</h1><p>Friday uses <strong>pyttsx3</strong> for spoken responses.</p><p>The project currently initializes the Windows <strong>SAPI5</strong> speech engine.</p><p>This means responses can be generated locally by the computer rather than requiring a cloud text-to-speech service.</p><p>Friday uses speech for interactions such as greetings, responses and command feedback.</p><p>At startup, the assistant determines the current time and responds with:</p><pre><code class="language-text">Good Morning!
</code></pre><p>or:</p><pre><code class="language-text">Good Afternoon!
</code></pre><p>or:</p><pre><code class="language-text">Good Evening!
</code></pre><p>followed by its startup greeting.</p><hr><h1>6. Physical Robot Communication</h1><p>One of the most important parts of Friday is the connection between the Python assistant and the physical robot.</p><p>The connection is configured in:</p><pre><code class="language-text">jarvis_config.py
</code></pre><p>The current configuration attempts to connect using:</p><pre><code class="language-text">COM11
9600 baud
</code></pre><p>Conceptually:</p><pre><code class="language-text">Python
   │
   │ PySerial
   │
   │ COM11 @ 9600
   ▼
USB / Serial
   │
   ▼
Microcontroller
   │
   ▼
Friday Robot
</code></pre><p>If the connection succeeds, the program reports:</p><pre><code class="language-text">Physical body connected.
</code></pre><p>If the controller cannot be reached, Friday can continue without the physical connection and reports that it cannot connect to its body.</p><hr><h1>7. Physical Commands</h1><p>Physical commands are implemented primarily inside:</p><pre><code class="language-text">physical.py
</code></pre><p>Recognized phrases are translated into small serial instructions.</p><p>Examples present in the current implementation include actions such as:</p>
Voice Command | Robot Action
-- | --
left | Movement/action assigned to left
right | Movement/action assigned to right
forward | Forward movement
dance | Dance routine
dab | Dab movement
sit | Sit routine
exercise | Exercise routine
ape | Ape-style routine
bow | Bow
shake hand | Handshake
hand down | Lower hand

<hr><h1>16. Hardware Architecture</h1><p>A typical Friday installation consists of:</p><pre><code class="language-text">┌──────────────────────┐
│      Computer        │
│                      │
│ Python Assistant     │
│ Microphone           │
│ Speakers             │
│ Webcam               │
└──────────┬───────────┘
           │
           │ USB Serial
           ▼
┌──────────────────────┐
│ Microcontroller      │
│ Friday.ino           │
└──────────┬───────────┘
           │
           ├──── Motor/Servo
           ├──── Motor/Servo
           ├──── Movement
           └──── Robot Actions
</code></pre><p>The computer therefore acts as the higher-level processing system while the microcontroller handles physical hardware operations.</p><hr><h1>17. Installation</h1><p>Clone the repository:</p><pre><code class="language-bash">git clone https://github.com/RehanAM006/Friday-Ai-bot.git
cd Friday-Ai-bot
</code></pre><p>Create a Python virtual environment:</p><pre><code class="language-bash">python -m venv env
</code></pre><p>On Windows:</p><pre><code class="language-powershell">env\Scripts\activate
</code></pre><p>Install the required Python packages.</p><p>Typical dependencies include:</p><pre><code class="language-bash">pip install pyttsx3
pip install SpeechRecognition
pip install wikipedia
pip install opencv-python
pip install pywhatkit
pip install pyserial
pip install face-recognition
</code></pre><p>Depending on the computer, microphone support may also require:</p><pre><code class="language-bash">pip install pyaudio
</code></pre><p>PyAudio installation can vary between operating systems.</p><hr><h1>18. Robot Setup</h1><p>Upload:</p><pre><code class="language-text">Friday.ino
</code></pre><p>to the microcontroller using the Arduino IDE.</p><p>After connecting the robot to the computer, identify its serial port.</p><p>The current project configuration uses:</p><pre><code class="language-python">serial.Serial("COM11", 9600)
</code></pre><p>If the controller appears on another port, modify the COM port inside:</p><pre><code class="language-text">jarvis_config.py
</code></pre><p>For example:</p><pre><code class="language-python">self.port = serial.Serial("COM5", 9600)
</code></pre><p>The baud rate used by Python and the microcontroller must match.</p><hr><h1>19. Running Friday</h1><p>After configuring the Python environment and robot connection, start the assistant with:</p><pre><code class="language-bash">python main.py
</code></pre><p>Friday will initialize its configuration, attempt to connect to its physical body, greet the user and begin listening for voice commands.</p><p>The basic runtime loop is:</p><pre><code class="language-text">Listen
  ↓
Recognize
  ↓
Interpret
  ↓
Desktop + Physical Handlers
  ↓
Execute
  ↓
Listen Again
</code></pre><hr><h1>20. Example Interaction</h1><h3>Desktop interaction</h3><pre><code class="language-text">User:
"What is the time?"

Friday:
[Processes the request and responds verbally]
</code></pre><h3>Information request</h3><pre><code class="language-text">User:
"Tell me about Albert Einstein."

Friday:
[Retrieves information and speaks the response]
</code></pre><h3>Robot interaction</h3><pre><code class="language-text">User:
"Forward"

Python:
Recognizes "forward"

physical.py:
Sends serial instruction

Robot:
Performs configured forward action
</code></pre><h3>Gesture</h3><pre><code class="language-text">User:
"Shake hand"

Friday:
Detects physical command
      ↓
Serial command sent
      ↓
Microcontroller receives command
      ↓
Robot performs handshake
</code></pre><hr><h1>21. Design Philosophy</h1><p>Friday demonstrates how multiple areas of computing can be combined into a single robotics project.</p><p>The project brings together:</p><p><strong>Artificial Intelligence &amp; Interaction</strong></p><p>Voice recognition and natural spoken interaction provide the human-machine interface.</p><p><strong>Software Engineering</strong></p><p>The application separates configuration, utilities, desktop functionality and physical functionality into different modules.</p><p><strong>Robotics</strong></p><p>Commands from the software layer can produce physical actions through the robot.</p><p><strong>Embedded Systems</strong></p><p>The microcontroller provides the interface between high-level Python commands and motors/servos.</p><p><strong>Computer Vision</strong></p><p>The webcam and OpenCV provide visual sensing capabilities.</p><p><strong>Internet Services</strong></p><p>Wikipedia, weather, web browsing, YouTube and messaging extend the assistant beyond the local machine.</p><hr><h1>22. Current Limitations</h1><p>The current implementation is primarily a personal/experimental robotics platform.</p><p>Some configuration is machine-specific. For example, the serial connection currently references <code inline="">COM11</code>, and the configured text-to-speech voice uses a Windows SAPI5 voice.</p><p>Speech recognition also depends on Google's recognition service, meaning voice recognition may require an internet connection.</p><p>The physical command protocol is intentionally simple and depends on the matching implementation in the microcontroller firmware.</p><hr><h1>23. Future Development</h1><p>Potential improvements to Friday include:</p><ul><li><p>Wake-word detection such as <strong>"Hey Friday"</strong></p></li><li><p>Offline speech recognition</p></li><li><p>More advanced natural-language command processing</p></li><li><p>LLM integration</p></li><li><p>Conversation memory</p></li><li><p>Improved face recognition</p></li><li><p>Object detection</p></li><li><p>Person tracking</p></li><li><p>Autonomous robot navigation</p></li><li><p>Ultrasonic obstacle avoidance</p></li><li><p>Wireless robot communication</p></li><li><p>ESP32-based control</p></li><li><p>Bluetooth/Wi-Fi control</p></li><li><p>Mobile application</p></li><li><p>Web dashboard</p></li><li><p>Improved command protocol</p></li><li><p>Configuration through <code inline="">.env</code> or YAML files</p></li><li><p>Cross-platform text-to-speech support</p></li><li><p>Robot telemetry and sensor feedback</p></li></ul><p>A particularly useful architectural improvement would be replacing fixed command checks with a structured command layer:</p><pre><code class="language-text">Voice
  ↓
Speech-to-Text
  ↓
Intent Detection
  ↓
Command Router
  │
  ├── Information
  ├── Desktop
  ├── Vision
  ├── Communication
  └── Robot
          ↓
     Serial Protocol
          ↓
     Microcontroller
</code></pre><p>This would make Friday significantly easier to expand.</p><hr><h1>24. Project Goal</h1><p>Friday is intended as an experimental <strong>personal assistant robot</strong> rather than only a software chatbot.</p><p>Its key concept is connecting:</p><pre><code class="language-text">Voice
+
Software
+
Computer Vision
+
Internet Services
+
Embedded Systems
+
Robotics
</code></pre><p>into one interactive system.</p><p>The computer provides the high-level intelligence and user interaction, while the microcontroller provides the bridge to the physical world.</p><hr><h1>25. Repository</h1><p>Project repository:</p><p><code inline="">RehanAM006/Friday-Ai-bot</code></p><p>The repository contains the Python assistant source code together with the microcontroller firmware required for the physical implementation.</p><hr><h2>👨‍💻 Author</h2><p><strong>Rehan Ahmad</strong></p><p>Friday AI Robot is a personal robotics and AI assistant project exploring voice interaction, computer automation, computer vision, embedded systems and physical human-machine interaction.</p></body></html><!--EndFragment-->
</body>
</html>