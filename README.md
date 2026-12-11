# Windows Python starter: Telehealth Prescription Verification

> Confirm the patient before a remote prescription is issued.

**Engine:** Liveness service, port 8093  
**Deployment:** On-premise Windows  
**Language:** Python  
**SDK repo:** [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows)

## Run it

1. Run `pip install -r requirements.txt`.
2. Start the liveness service on port 8093 and activate it.
3. Run `uvicorn main:app --port 8000`.

## Troubleshooting

- **Error -19, image not suitable.** Send a clear, decodable JPEG with one face.
- **No authentication on the service.** Keep it on 127.0.0.1 or behind a gateway before exposing it.

## How it works

```
Browser  ->  Backend (Python, :8000)  ->  FaceOnLive service (:8093)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Files

- `main.py`
- `sdk_client.py`
- `requirements.txt`

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8093` | Address of the on-premise service |

## About the use case

Prescribers need to know the patient is present. Keep the consultation record separate from biometric results.

## Feedback

Found something off? Open an issue here. Engine questions belong in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
