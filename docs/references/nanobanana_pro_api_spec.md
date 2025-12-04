# Nano Banana Pro API Specification

This document outlines the API specification for the Nano Banana Pro image generation model, detailing available endpoints, parameters, and examples.

## Image Generation

The primary endpoint generates images from a text prompt and allows for significant customization through various parameters.

### Endpoint

`POST /generate/image`

### Parameters

| Parameter | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| `prompt` | string | The text description of the desired image. | Yes |
| `image_size` | Enum or Object | The size of the generated image. Can be a predefined enum (e.g., `landscape_4_3`) or a custom object with `width` and `height` properties for specific resolutions. When `image_size` is an object, `aspect_ratio` might be overridden. Defaults to `landscape_4_3`. | No |
| `aspect_ratio` | Enum | The desired aspect ratio for the generated image. This parameter is used when `image_size` is not a custom object. | No |
| `negative_prompt` | string | A description of elements to exclude from the image. | No |
| `num_images` | integer | The number of images to generate. Defaults to 1. | No |
| `num_inference_steps` | integer | The number of inference steps to perform. Higher values can improve detail but increase processing time. Defaults to `28`. | No |
| `guidance_scale` | float | Controls how strictly the model adheres to the prompt. Higher values mean stricter adherence. Defaults to `3.5`. | No |
| `seed` | integer | A seed for reproducible image generation. Using the same seed with the same prompt will yield the same result. | No |
| `output_format` | Enum | The desired output format for the generated images. Defaults to `jpeg`. | No |
| `enhance_prompt` | boolean | If true, the model will attempt to expand upon the prompt for potentially better results. | No |
| `enable_safety_checker` | boolean | Toggles the built-in safety checker. Defaults to `true`. | No |

### Predefined Values

#### `image_size` / `aspect_ratio` Enums

- **Square**: `square`, `square_hd` (1:1)
- **Portrait**: `portrait_4_3` (3:4), `portrait_16_9` (9:16)
- **Landscape**: `landscape_4_3` (4:3), `landscape_16_9` (16:9)

#### `output_format` Enums

- `jpeg`
- `png`
- `webp`

### Example Usage (cURL)

Here is an example of how to call the API using cURL to generate a high-resolution, wide-aspect-ratio image.

```bash
curl -X POST https://api.nanobanana.pro/generate/image \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d 
'{'
  "prompt": "A photorealistic image of a majestic lion in the savanna at sunset, dramatic lighting.",
  "negative_prompt": "cartoon, blurry, low quality",
  "aspect_ratio": "16:9",
  "num_inference_steps": 35,
  "guidance_scale": 4.0,
  "output_format": "png",
  "enhance_prompt": true,
  "seed": 123456789
}'
```

### Custom Image Size (2K, 4K equivalent resolutions)

To specify a custom resolution like 2K or 4K, provide an `image_size` object with `width` and `height` properties. Note that while there are no direct "2K" or "4K" enum values, you can specify these resolutions numerically.

- **Common 2K (Quad HD) Resolutions**: 2560x1440 (16:9), 2048x1080 (DCI 2K)
- **Common 4K (Ultra HD) Resolutions**: 3840x2160 (16:9), 4096x2160 (DCI 4K)

```json
{
  "prompt": "A detailed illustration of a futuristic city at night, neon lights.",
  "image_size": {
    "width": 3840, 
    "height": 2160 
  },
  "output_format": "png"
}
```

**Note**: When `image_size` is specified as an object with `width` and `height`, the `aspect_ratio` parameter will likely be ignored or overridden by the custom dimensions. It is recommended to choose either `image_size` (with enum or custom object) or `aspect_ratio` for controlling the output dimensions, to avoid potential conflicts.