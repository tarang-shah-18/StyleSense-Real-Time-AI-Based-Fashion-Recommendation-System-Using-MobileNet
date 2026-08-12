# StyleSense: Real-Time AI-Based Fashion Recommendation System Using MobileNet

Welcome to **StyleSense**, an AI-powered Flutter application designed to be your personal virtual stylist! StyleSense helps you discover your body shape, recommends tailored outfits and necklines, tests your fashion knowledge, and classifies your outfits using a built-in Machine Learning model.

## ✨ Features

- **🧠 AI Outfit Classifier**: Upload an image of an outfit, and our custom TensorFlow Lite model will classify it into categories like *Business*, *Casual*, *Night Party*, *Sports*, *Wedding*, or *Other*, and suggest the perfect occasion to wear it.
- **👗 Body Shape Analysis & Recommendations**: Discover your body shape (Apple, Pear, Hourglass, Rectangle, or Triangle) and get customized dress recommendations that flatter your unique figure.
- **🎨 Color Theory & Selection**: Learn how to balance your outfit's color palette based on professional color theory principles.
- **👕 Virtual Try-On**: Visualize how different outfits might look on you.
- **👔 Neckline Recommendation**: Find the perfect neckline that suits your style and body type.
- **🎯 Find The Dress**: A dedicated module to help you discover the ideal dress for your upcoming events.
- **🎮 Fashion Quiz Game**: Test your fashion knowledge and have fun while learning more about style!

## 🛠️ Tech Stack

- **Framework**: [Flutter](https://flutter.dev/) (Dart)
- **Machine Learning**: TensorFlow Lite (`tflite_flutter`) for on-device outfit classification
- **Image Processing**: `image_picker`, `image` for handling and resizing uploaded photos
- **Animations & UI**: `flutter_animate`, `flutter_spinkit`, `flutter_fortune_wheel`, `confetti`

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (^3.7.2)
- Android Studio / VS Code
- A physical device or emulator to run the app

### Installation

1. **Clone the repository** (if you haven't already):
   ```bash
   git clone <repository-url>
   ```

2. **Navigate to the project directory**:
   ```bash
   cd Stylesense-An-AI-Outfit-Recommender-main
   ```

3. **Install dependencies**:
   ```bash
   flutter pub get
   ```

4. **Run the app**:
   ```bash
   flutter run
   ```

## 📁 Project Structure

- `lib/` - Contains the main Dart source code.
  - `home_page.dart` - The main dashboard with navigation to all features.
  - `outfit_classifier_page.dart` - The TFLite-powered ML classification screen.
  - `body_shape_page.dart` & shape-specific pages (e.g., `apple_page.dart`) - Body shape UI and recommendations.
  - `color_theory_page.dart` & `color_selection_page.dart` - Color palette features.
  - `fashion_quiz_page.dart` & `spinning_wheel_page.dart` - Interactive fashion quizzes.
- `assets/` - Contains all static images, icons, and the TFLite model (`model.tflite` & `labels.txt`).

## 🧠 Machine Learning Model
The AI Outfit Classifier uses a TensorFlow Lite model located in `assets/model/model.tflite`. It processes images locally on your device, ensuring privacy and fast inference times without needing a server connection.

---
*Unleash Your Inner Fashionista with StyleSense!*
