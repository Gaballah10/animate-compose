# 🌀 Compose Orbit

**Delightful, physics-based animations in Jetpack Compose**

A collection of real-world animation examples built with Jetpack Compose, from bouncing entrances and infinite rotations to celestial orbits (sun & moon) and custom animated shadows.

> 💡 Perfect for developers who want to go beyond basic fades and create **immersive, playful UIs** with Compose Animation APIs.

---

## 📑 Table of Contents

- [Features](#-features)
- [Animation Preview](#-animation-preview)
- [Tech Stack](#-tech-stack)
- [How It Works](#-how-it-works)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Customization](#-customization)
- [Learning Resources](#-learning-resources)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🌟 Features

- ✨ Bouncing entrance with spring physics
- 🔄 Infinite slow rotation (±50° rocking)
- 🌞🌙 Sun & moon orbiting in opposite directions
- 🖼️ Animated fake shadows (scale + alpha)
- 📱 ConstraintLayout-compatible & preview-ready

---

## 🎥 Animation Preview

<!--
  To show the video player here:
  1. Delete this comment block.
  2. Drag and drop screenshots/animation_video.mp4 into the GitHub editor.
  3. GitHub inserts a link like https://github.com/user-attachments/assets/...
     Leave that link on its own line right below this comment.
-->

[▶️ Watch the demo video](screenshots/animation_video.mp4)

---

## 🛠️ Tech Stack

- Jetpack Compose (`androidx.compose.*`)
- `Animatable`, `spring()`, `tween()`, `LaunchedEffect`
- `ConstraintLayout Compose`
- Vector drawables & image resources
- Kotlin
- Gradle (Kotlin DSL / Groovy, depending on your setup)

---

## 🧠 How It Works

Each animation is built from a small set of Compose animation building blocks. The snippets below are simplified examples that show the idea behind each effect.

### 1. Bouncing entrance (spring physics)

An `Animatable` starts off-screen or scaled down, then a `spring()` spec animates it into place with a natural bounce.

```kotlin
val scale = remember { Animatable(0f) }

LaunchedEffect(Unit) {
    scale.animateTo(
        targetValue = 1f,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioMediumBouncy,
            stiffness = Spring.StiffnessLow
        )
    )
}
```

### 2. Infinite rocking rotation (±50°)

An infinite transition moves the rotation back and forth. `RepeatMode.Reverse` creates the rocking motion.

```kotlin
val infiniteTransition = rememberInfiniteTransition(label = "rocking")
val rotation by infiniteTransition.animateFloat(
    initialValue = -50f,
    targetValue = 50f,
    animationSpec = infiniteRepeatable(
        animation = tween(durationMillis = 4000, easing = LinearEasing),
        repeatMode = RepeatMode.Reverse
    ),
    label = "rotation"
)
```

### 3. Sun & moon orbiting in opposite directions

Two objects share the same orbit logic, but one rotates clockwise and the other counter-clockwise (opposite angles). Each position is computed from the angle using sine and cosine.

```kotlin
val angle by infiniteTransition.animateFloat(
    initialValue = 0f,
    targetValue = 360f,
    animationSpec = infiniteRepeatable(tween(10000, easing = LinearEasing)),
    label = "orbit"
)

// Sun: angle        Moon: -angle (opposite direction)
val sunX = radius * cos(Math.toRadians(angle.toDouble())).toFloat()
val sunY = radius * sin(Math.toRadians(angle.toDouble())).toFloat()
```

### 4. Animated fake shadow (scale + alpha)

Instead of an expensive real shadow, a blurred shape underneath changes its **scale** and **alpha** in sync with the main object. When the object moves up, the shadow shrinks and fades. When it comes down, the shadow grows and darkens.

---

## 🚀 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (latest stable version recommended)
- JDK 17 or newer
- An Android emulator or a physical device

### Installation

```bash
git clone https://github.com/Gaballah10/animate-compose.git
cd animate-compose
```

### Run the project

1. Open the project in **Android Studio**.
2. Wait for **Gradle sync** to finish.
3. Select an emulator or connected device.
4. Click **Run ▶️**.

> Tip: Since the composables are preview-ready, you can also open any animation file and use the **Preview** pane to see it without running the full app.

---

## 📂 Project Structure

```
animate-compose/
├── .idea/              # Android Studio project settings
├── app/                # Main application module (Compose UI and animations)
├── gradle/             # Gradle wrapper and version configuration
├── kotlin/             # Kotlin build and session files
├── screenshots/        # Demo media
│   └── animation_video.mp4
├── .gitignore
└── README.md
```

---

## 🎛️ Customization

Experiment with these values to change how each animation feels:

| Parameter | Where | Effect |
|---|---|---|
| `dampingRatio` | `spring()` | Lower means more bounce; higher means less bounce |
| `stiffness` | `spring()` | Lower means slower, softer motion; higher means snappier |
| `durationMillis` | `tween()` | Speed of rotation and orbit |
| `initialValue` / `targetValue` | `animateFloat` | Rocking angle range (for example `-50f` to `50f`) |
| `radius` | orbit math | Size of the sun and moon orbit |
| `easing` | `tween()` | `LinearEasing` for constant speed, `FastOutSlowInEasing` for natural motion |
| Shadow `scale` / `alpha` range | fake shadow | How strong and how large the shadow effect looks |

---

## 📚 Learning Resources

- [Jetpack Compose Animation Overview](https://developer.android.com/develop/ui/compose/animation/introduction)
- [Animatable API](https://developer.android.com/develop/ui/compose/animation/value-based)
- [Spring and Tween specs](https://developer.android.com/develop/ui/compose/animation/customize)
- [ConstraintLayout in Compose](https://developer.android.com/develop/ui/compose/layouts/constraintlayout)

---

## 🤝 Contributing

Contributions, ideas, and improvements are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-animation`
3. Commit your changes: `git commit -m "Add my animation"`
4. Push to the branch: `git push origin feature/my-animation`
5. Open a Pull Request

---

## 👤 Author

**Gaballah10**
GitHub: [@Gaballah10](https://github.com/Gaballah10)

If you found this useful, consider giving the repo a ⭐
