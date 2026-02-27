# Android Setup Instructions

Follow these steps to set up the Android development environment for the Gemini CLI project:

## Prerequisites
1. **Java Development Kit (JDK)**: Download and install the latest version of JDK.
   - Check the installation:
     ```bash
     java -version
     ```

2. **Android Studio**: Download and install Android Studio from the official website.
   - Ensure to install the necessary SDKs and tools during the installation.

3. **Android SDK**: Verify that you have the Android SDK installed.
   - This usually comes with Android Studio, but you can also install it separately if needed.

## Installation Steps
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/olanado/gemini-cli.git
   cd gemini-cli
   ```

2. **Open Android Studio**
   - Import the project by navigating to `File -> New -> Import Project` and selecting the project directory.

3. **Configure SDK Manager**:
   - Go to `Tools -> SDK Manager` to check if the required Android version and build tools are installed.

4. **Build the Project**:
   - Click on the `Build` menu and select `Rebuild Project` to ensure everything is set up correctly.

5. **Run the Application**:
   - Connect an Android device or use the Android Emulator.
   - Click on the green play button in Android Studio to run the application.

## Additional Tips
- Ensure that your device has USB debugging enabled if you're using a physical device.
- Keep your SDK and tools updated for the best experience.