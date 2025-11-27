
# Counter App

A simple demonstration application built with Kotlin and Jetpack Compose to illustrate basic UI layout, state management, and user interaction in Android development.

## Key Features

  * **Custom Initial Value:** Users can input a starting integer value for the counter.
  * **Interactive Controls:** Dedicated buttons to add or subtract specific amounts from the current counter value.
  * **Reactive UI:** The display updates immediately to reflect the current state, demonstrating Compose's state management capabilities (using `rememberSaveable`).
  * **Themed:** Utilizes a custom Compose theme (`L5Test3Theme`) for consistent styling.

## Tech Stack

  * **Language:** Kotlin
  * **Framework:** Android SDK
  * **UI Toolkit:** Jetpack Compose (Modern, declarative UI framework)
  * **IDE:** Android Studio

##  Project Structure Overview

Based on the file view and imports, the key components are:

  * **`MainActivity.kt`**: Contains the main entry point for the application (`MainActivity` extending `ComponentActivity`). It sets the Compose content using `setContent`.
  * **`L5Test3Theme`**: The custom theme file (likely `ui.theme.L5Test3Theme`) that defines the app's colors, typography, and shapes.
  * **`CounterApp()` Composable**: This is the main UI function defined within `MainActivity.kt` (or a related file) that holds the application's layout and logic, including:
      * **Input Field:** For entering the starting value (as shown with "300" in the screenshot).
      * **Counter Display:** The main text showing the current count (e.g., "Counter: 305").
      * **Control Buttons:** Composables for increasing and decreasing the count (e.g., "Counter + 5", "Counter - 2").

## ⚙️ Dependencies (Key Imports)

The application relies heavily on the Jetpack Compose libraries:

| Import | Purpose |
| :--- | :--- |
| `androidx.compose.foundation.layout.*` | Core layout elements like `Row`, `Column`, `Modifier.padding()`. |
| `androidx.compose.material3.*` | Provides Material Design 3 components like `Button`, `Text`, and `MaterialTheme`. |
| `androidx.compose.runtime.*` | Essential for **State Management** (`rememberSaveable`, `@Composable` annotation). |
| `androidx.compose.ui.Modifier` | Used to decorate or augment composables (size, alignment, padding, etc.). |
| `androidx.compose.ui.text.input.KeyboardType` | Used to configure the input field for numerical entry. |

##  Setup and Run

To run this project, you will need **Android Studio** installed.

1.  **Clone the Repository:**
    ```bash
    git clone [REPOSITORY_URL_HERE]
    ```
2.  **Open in Android Studio:**
      * In Android Studio, select **File** \> **Open** and navigate to the project directory.
3.  **Sync Gradle:**
      * Allow Android Studio to sync the Gradle files and download all necessary dependencies.
4.  **Run the App:**
      * Select an **Emulator** (e.g., Medium Phone API 35) or connect a physical device.
      * Click the **Run** button (green triangle).

The application should launch, presenting the counter interface as seen in the screenshot.

##  Code Snippet Highlights

The core of the UI logic lies in the `CounterApp()` composable, which likely uses a structure similar to this:

```kotlin
@Composable
fun CounterApp() {
    // State variable to hold the counter value, 
    // preserved across configuration changes (like rotation)
    var count by rememberSaveable { mutableStateOf(0) }
    
    // State variable for the user's input string
    var inputValue by rememberSaveable { mutableStateOf("") }

    Column(
        // Use Modifier to fill the screen and add padding
        modifier = Modifier.fillMaxSize().padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center 
    ) {
        // ... Input field and Counter display logic ...

        // Example of a button that modifies the state
        Button(onClick = { count += 5 }) {
            Text("Counter + 5")
        }
        // ... Other buttons ...
    }
}
```
