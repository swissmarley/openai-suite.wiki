# Features

## ChatGPT

**Endpoint**: `/chat`

- Engage with different GPT models for natural language conversations.
- Example Usage:
```bash
response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": "Hello, how are you?"}]
)
```

## Vision Image Analysis
**Endpoint**: `/vision`

- Analyze and gain insights from images using OpenAI’s vision capabilities.
- Example Usage:
```bash
response = openai.Image.create(
    model="image-alpha-001",
    image=open("path_to_image.jpg", "rb")
)
```

## Image Generation from Text
**Endpoint**: `/generate-image`

- Generate images based on textual descriptions.
- Example Usage:
```bash
response = openai.Image.create(
    model="image-alpha-001",
    prompt="A futuristic city with flying cars"
)
```

## Generate Audio from Text
**Endpoint**: `/text-to-audio`

- Convert text input into spoken audio.
- Example Usage:
```bash
response = openai.Audio.create(
    model="audio-davinci-002",
    text="Hello, this is a generated audio."
)
```

## Audio to Text Transcription
**Endpoint**: `/audio-to-text`

- Transcribe audio files into text.
- Example Usage:
```bash
response = openai.Audio.transcribe(
    model="audio-davinci-002",
    file=open("path_to_audio.wav", "rb")
)
```

## Image Inpainting
**Endpoint**: `/inpainting`

- Modify images by inpainting missing or undesired parts.
- Example Usage:
```bash
response = openai.Image.create_inpainting(
    image=open("path_to_image.jpg", "rb"),
    mask=open("path_to_mask.png", "rb"),
    prompt="Fill the missing parts with greenery"
)
```
