# JARVIS - Desktop Voice Assistant  

A Python-based desktop voice assistant built using **Tkinter**, **Speech Recognition**, **pyttsx3**, and other libraries.  
JARVIS can perform tasks such as telling the time & date, searching Wikipedia, opening websites, taking screenshots, playing music, and more.  

---

##  Features
-  **Text-to-Speech** with `pyttsx3`
-  **Speech Recognition** using `speech_recognition`
-  Tells **current time & date**
-  Opens websites like **Google, YouTube, Stack Overflow**
-  Plays random music from your system
-  Takes screenshots and saves them to your `Pictures` folder
-  Can **remember notes** (stored in `data.txt`)
-  Searches **Wikipedia** and reads out results
-  Opens Chrome and allows voice-based searching
-  Friendly greetings & conversation responses  

---

## Requirements
Make sure you have the following Python libraries installed:  

```bash
pip install pyttsx3
pip install SpeechRecognition
pip install wikipedia
pip install pyautogui
pip install pyaudio
```


##  How to Run
1. Clone or download this repository.  
2. Save the script (e.g., `jarvis.py`).  
3. Run the program:
   ```bash
   python jarvis.py
   ```
4. Speak commands like:
   - "time" → Tells the current time  
   - "date" → Tells the current date  
   - "open YouTube" → Opens YouTube  
   - "wikipedia Elon Musk" → Reads summary from Wikipedia  
   - "play music" → Plays random song from `Music` folder  
   - "screenshot" → Takes and saves a screenshot  
   - "remember that ..." → Saves your note  
   - "do you remember anything" → Recalls your saved note  
   - "offline" / "off" → Exits the program  

---

##  Project Structure
```
Jarvis-Assistant
 ┣  jarvis.py        # Main Python file       
 ┗  README.md        # Documentation
```

---

## 📋 Command Cheat Sheet

| Command                  | Action                                    |
|---------------------------|-------------------------------------------|
| **time**                 | Tells the current time                   |
| **date**                 | Tells the current date                   |
| **who are you**          | Introduces the assistant                 |
| **how are you**          | Friendly response                        |
| **wikipedia <topic>**    | Fetches summary from Wikipedia           |
| **open YouTube**         | Opens YouTube in browser                 |
| **open Google**          | Opens Google in browser                  |
| **open Stack Overflow**  | Opens Stack Overflow                     |
| **play music**           | Plays a random song from Music folder    |
| **open Chrome**          | Opens Google Chrome                      |
| **search on Chrome**     | Voice-based search on Chrome             |
| **remember that ...**    | Saves your note in data.txt              |
| **do you remember anything** | Reads saved note                     |
| **screenshot**           | Takes a screenshot and saves it          |
| **offline / off**        | Exits the program                        |

---

## 💡 Future Enhancements
- Add **GUI interface** controls (using Tkinter buttons)  
- Integrate with **APIs** (weather, news, etc.)  
- Support **custom wake word detection**  
- Add **email sending & calendar integration**  

