# RunPod Qwen Request Samples

This folder contains copyable request templates for the Qwen ComfyUI worker running on RunPod.

## Files

- `request_safe_edit.json`: ready-to-send single-image edit request using `fdfdf222.PNG`
- `sample_single_image_edit.template.json`: template for one input image
- `sample_text_to_image.template.json`: template with no input image
- `sample_multi_image_two_characters.template.json`: template for base scene plus two character reference images
- `sample_multi_image_character_object.template.json`: template for base scene plus one character and one object reference image

## Important

- For any template with `images`, replace each `PUT_BASE64_..._HERE` value with real base64 image data.
- Keep the `name` fields exactly matched to the filenames used by the `LoadImage` nodes inside the workflow.
- The baked image `docker.io/anson1788/qwen-comfyui-runpod:baked-v1` already includes the required model files.
- Your RunPod request format should always be `{ "input": { ... } }`.

## Quick Send

PowerShell:

```powershell
curl.exe --location "https://api.runpod.ai/v2/YOUR_ENDPOINT_ID/run" `
  --header "Content-Type: application/json" `
  --header "Authorization: Bearer YOUR_RUNPOD_API_KEY" `
  --data "@C:\Users\anson\Desktop\runpod\sample_text_to_image.template.json"
```

WSL/bash:

```bash
curl --location "https://api.runpod.ai/v2/YOUR_ENDPOINT_ID/run" \
  --header "Content-Type: application/json" \
  --header "Authorization: Bearer YOUR_RUNPOD_API_KEY" \
  --data @/mnt/c/Users/anson/Desktop/runpod/sample_text_to_image.template.json
```

## Building Requests From The Repo

From WSL you can also generate requests from the repo helper:

```bash
cd ~/runpod-qwen/worker-comfyui
python3 scripts/build_qwen_request.py --workflow-name text-to-image --prompt "a cinematic portrait at blue hour"
```

Supported workflow names:

- `single-image-edit`
- `text-to-image`
- `multi-image-two-characters`
- `multi-image-character-object`
