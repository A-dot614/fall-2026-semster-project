# GPA Alchemy ☕

An on-device GPA estimator. Answer questions about your study habits and lifestyle, and the app turns them into an estimated GPA. It runs in the browser, and your answers are processed on your device.

## Features

- **Journey:** step-by-step questions (age, major, study hours, attendance, sleep, screen time, stress and more)
- **Verdict:** estimated GPA, factors lifting or lowering it, what-if options and tips
- **Lab:** live GPA, load your own `.onnx` model, randomize, reset and export a JSON report
- **Heuristic fallback:** used when the ONNX model or ONNX Runtime is unavailable
- **Keyboard shortcuts:** `Enter` next, `←` `→` navigate, `M` mute

## Tech Stack

- Rust and Leptos (client-side rendering), compiled to WebAssembly
- Trunk for the build
- ONNX Runtime Web 1.20.1 (loaded from jsDelivr)
- Model exported with skl2onnx
- Google Fonts

## Project Structure

This package contains the compiled build only, not the Rust source.

```
dist/
├── index.html
├── grade_brew-*.js                     # WASM loader and bindings
├── grade_brew-*_bg.wasm                # Application logic
├── styles-*.css                        # Styling
└── gpa_model_with_preprocessing.onnx   # GPA model
```

## Running Locally

Requirements: Python 3 (or any static file server) and a modern browser with WebAssembly support.

```bash
cd dist
python3 -m http.server 8080
```

Open `http://localhost:8080`.

Opening `index.html` directly from disk will not work.

## Deployment

Upload the contents of `dist/` to any static host. Serve it from the domain root, because asset paths start with `/`. Make sure `.wasm` files are served as `application/wasm`.

## Model Inputs

The bundled model takes 34 separate inputs, each of shape `[N, 1]`:

| Group | Inputs |
|---|---|
| Habits | `age`, `study_hours_per_day`, `class_attendance_percent`, `sleep_hours`, `screen_time_hours`, `social_media_hours`, `gaming_hours`, `exercise_hours_per_week`, `mental_stress_level`, `AI_tool_usage_hours`, `exam_preparation_days`, `coffee_consumption_per_day`, `extracurricular_hours_per_week` |
| Job | `is_part_time_job`, `is_not_part_time_job` |
| Gender | `is_male`, `is_female` |
| Major | `law`, `economics`, `medicine`, `physics`, `biology`, `computer_science`, `engineering`, `business`, `mathematics`, `psychology` |
| Relationship | `relationship` |
| Financial status | `rich`, `average`, `poor` |
| Internet | `net_high`, `net_average`, `net_low` |

Output: `transformed_column`

## Known Issue (to verify)

The app's Lab screen says it expects a single `float32 [1,35]` input, which does not match the bundled model's 34 named inputs. The model may fail to run, leaving the app on the heuristic engine. Check the engine status in the app.

## Disclaimer

The GPA shown is an estimate, not an official or guaranteed result.
