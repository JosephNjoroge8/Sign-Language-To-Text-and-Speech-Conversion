# Sign Language to Text and Speech Conversion

A real-time application that converts American Sign Language (ASL) gestures into text and speech using computer vision

## Features

- Real-time hand gesture detection and tracking
- Conversion of ASL signs to text
- Word suggestion and correction
- Text-to-speech functionality
- User-friendly graphical interface

## System Requirements

- Python 3.6+
- Webcam

## Dependencies

- OpenCV
- TensorFlow/Keras
- cvzone
- NumPy
- Pillow (PIL)
- pyttsx3
- tkinter
- pyenchant

## Installation

1. Clone this repository:
2. Navigate to the project directory:
cd Sign-Language-To-Text-and-Speech-Conversion

3. Install required dependencies:
pip install -r requirements.txt
4.

## Usage

1. Run the application:
   python final_pred.py
2. Position your hand in front of the webcam and form ASL signs.
3. Use the following gestures for special actions:
- Specific hand configuration for "Space"
- Another specific configuration for "Backspace"
- "Next" gesture to confirm character entry
4. The recognized letters will appear on screen.
5. Suggested words will appear at the bottom of the interface.
6. Click "Speak" to hear the constructed text.
7. Click "Clear" to reset the text.

## How It Works

1. **Hand Detection**: The application uses the HandTrackingModule from cvzone to detect and track hand landmarks.
2. **Feature Extraction**: Hand landmarks are mapped onto a white canvas to create a consistent visual representation.
3. **Classification**: A pre-trained CNN model classifies the hand gesture into one of 8 primary groups.
4. **Rule-Based Refinement**: Geometric rules refine the classification to identify specific letters.
5. **Word Construction**: Recognized letters are assembled into words with spell-checking suggestions.
6. **Speech Synthesis**: Constructed text can be converted to speech on demand.

## Project Structure

- `final_pred.py`: Main application file containing the GUI and recognition logic
- `cnn8grps_rad1_model.h5`: Pre-trained CNN model for gesture classification
- `white.jpg`: Background image for hand landmark visualization
- `requirements.txt`: List of required Python packages

## License

[Include your chosen license here]

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
