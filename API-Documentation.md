# API Documentation

The application provides several endpoints to interact with the OpenAI API. Below are the primary endpoints and their descriptions:

- **Chat** (`/chat`): Handles chat interactions.
- **Vision** (`/vision`): Processes and analyzes images.
- **Generate Image** (`/generate-image`): Creates images from text prompts.
- **Text to Audio** (`/text-to-audio`): Converts text to audio.
- **Audio to Text** (`/audio-to-text`): Transcribes audio files.
- **Inpainting** (`/inpainting`): Inpaints missing parts of images.

## Example API Calls

Here's how you can interact with the API endpoints using different languages:

### cURL

```bash
curl -X POST http://127.0.0.1:5000/chat \
-H "Content-Type: application/json" \
-d '{
        "model": "gpt-4o",
        "messages": [{"role": "user", "content": "Tell me a joke"}]
    }'
```

### Python
```bash
import requests

url = "http://127.0.0.1:5000/chat"
payload = {
    "model": "gpt-4o",
    "messages": [{"role": "user", "content": "Write a haiku about ai"}]
}
response = requests.post(url, json=payload)
print(response.json())
```

### node.js (axios)
```bash
const axios = require('axios');

const url = "http://127.0.0.1:5000/chat";
const payload = {
    model: "gpt-4o",
    messages: [{ role: "user", content: "Write a cheatsheet for excel" }]
};

axios.post(url, payload)
    .then(response => {
        console.log(response.data);
    })
    .catch(error => {
        console.error("There was an error making the request:", error);
    });
```