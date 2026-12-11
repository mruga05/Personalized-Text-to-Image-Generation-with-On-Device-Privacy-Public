# Personalized Text-to-Image Generation with On-Device Privacy

> **Status: work in progress.** This is a group project under active development. This repository is a public showcase only. The source code is private.

An offline desktop app that turns a few photos of you and a short text description into a new image of **you**, generated entirely on your own computer.

**No cloud. No external APIs. Your photos never leave your device.**

---

## Why this project?

Most AI photo tools ask you to upload your face to a server you can't see. We wanted to find out how far a fully private, on-device alternative can go on an ordinary laptop, without needing a high-end GPU.

## What it does

1. **Upload 5 to 10 photos** of the same person.
2. **Describe the picture you want** in plain words, for example *"woman at a beach at sunset"*.
3. **Get a new image** that keeps your face recognizable, generated and stored locally.

You can ask for a framing in your prompt:

| You write | You get |
|---|---|
| *close-up* | Head and shoulders |
| *(nothing)* | Upper body (default) |
| *sitting* | A seated pose |
| *full body* | The whole figure |

## Key features

- **Fully offline:** works without an internet connection after installation
- **Privacy by design:** photos and results stay on your device
- **Runs on a regular CPU:** no dedicated graphics card required
- **Identity check:** the app verifies that the uploaded photos show the same person
- **Simple desktop interface** for non-technical users
- **Safeguards** such as prompt filtering and an image safety check are being built in

## How it works (high level)

```
Your photos  ->  Face analysis & identity check
Your prompt  ->  Prompt understanding (framing, scene, clothing)
                         |
                         v
              Local image generation on your CPU
                         |
                         v
        Face personalization + skin tone matching
                         |
                         v
              Quality check, then saved locally
```

The details of the implementation are not published in this repository.

## Built with

Python, PyTorch, Stable Diffusion (via Hugging Face Diffusers), InsightFace, FastAPI, React, Vite, Tailwind CSS and Tauri.

## Screenshots

<!-- Add images to the assets/ folder, then uncomment and edit these lines. -->
<!-- ![Upload screen](assets/upload.png) -->
<!-- ![Result](assets/result.png) -->

*Screenshots coming soon.*

## Demo

<!-- ![Demo](assets/demo.gif) -->

*Demo video coming soon.*

## Current limitations

- Generating one image takes a few minutes on a typical CPU.
- The generated face is **close** to the original, not an exact copy.
- Close-up and upper-body images look best. Sitting and full-body images show a smaller, less detailed face.
- Complex scenes, hands and multiple people are still hard for the underlying model.

## Roadmap

- [x] Offline generation pipeline on CPU
- [x] Desktop app with local backend
- [x] Pose and framing from the prompt (close-up, upper body, sitting, full body)
- [ ] Better face quality and sharpness
- [ ] Faster generation
- [ ] Optional GPU mode for higher quality
- [ ] Installer for non-technical users

## Responsible use

This app creates realistic images of real people. Please only use photos of **yourself or people who have agreed**. Requests for nude or sexual images are not supported.

## Contact

[LinkedIn](https://www.linkedin.com/in/mrugakshi-kulkarni-b66538301/)
