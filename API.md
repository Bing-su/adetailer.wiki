## Default

```json
{
  "prompt": "masterpiece, 1girl, <lora:march7th:1>",
  "sampler_name": "Euler",
  "alwayson_scripts": {
    "After Detailer": {
      "args": [
        true,
        {
          "ad_model": "face_yolov8n.pt",
          "ad_prompt": "",
          "ad_negative_prompt": "",
          "ad_conf": 30,
          "ad_mask_min_ratio": 0.0,
          "ad_mask_max_ratio": 1.0,
          "ad_dilate_erode": 32,
          "ad_x_offset": 0,
          "ad_y_offset": 0,
          "ad_mask_merge_invert": "None",
          "ad_mask_blur": 4,
          "ad_denoising_strength": 0.4,
          "ad_inpaint_full_res": true,
          "ad_inpaint_full_res_padding": 0,
          "ad_use_inpaint_width_height": false,
          "ad_inpaint_width": 512,
          "ad_inpaint_height": 512,
          "ad_use_steps": true,
          "ad_steps": 28,
          "ad_use_cfg_scale": false,
          "ad_cfg_scale": 7.0,
          "ad_restore_face": false,
          "ad_controlnet_model": "None",
          "ad_controlnet_weight": 1.0
        }
      ]
    }
  }
}
```

The first `true` (ad_enable) is not required. In this case, ad_enable will be `true`.

## Minimum

```json
{
  "prompt": "masterpiece, 1girl, <lora:march7th:1>",
  "sampler_name": "Euler",
  "alwayson_scripts": {
    "After Detailer": {
      "args": [
        {
          "ad_model": "face_yolov8n.pt"
        }
      ]
    }
  }
}
```

All omitted arguments will have default values. Note that the default value for `ad_model` is `"None"`.

Default means adetailer's default, not user's default.

## 3 or more models

```json
{
  "prompt": "masterpiece, 1girl, <lora:march7th:1>",
  "sampler_name": "Euler",
  "alwayson_scripts": {
    "After Detailer": {
      "args": [
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "person_yolov8s-seg.pt"
        },
        {
          "ad_model": "face_yolov8n.pt"
        }
      ]
    }
  }
}
```

You can send as many models as you want. However, requests that exceed the max models set in the settings tab will be ignored.

## Type

Since I use [pydantic](https://github.com/pydantic/pydantic), the type doesn't matter if it can be interpreted as such.

```json
{
  "prompt": "masterpiece, 1girl, <lora:march7th:1>",
  "sampler_name": "Euler",
  "alwayson_scripts": {
    "After Detailer": {
      "args": [
        true,
        {
          "ad_model": "face_yolov8n.pt",
          "ad_prompt": "",
          "ad_negative_prompt": "",
          "ad_conf": "30",
          "ad_dilate_erode": "32",
          "ad_x_offset": "0",
          "ad_y_offset": "0",
          "ad_mask_blur": "4",
          "ad_denoising_strength": "0.4",
          "ad_inpaint_full_res": "yes",
          "ad_inpaint_full_res_padding": "0",
          "ad_use_inpaint_width_height": "0",
          "ad_inpaint_width": "512",
          "ad_inpaint_height": "512",
          "ad_use_steps": "trUE",
          "ad_steps": "28",
          "ad_use_cfg_scale": "off",
          "ad_cfg_scale": "7.0",
          "ad_controlnet_model": "None",
          "ad_controlnet_weight": "1.0"
        }
      ]
    }
  }
}
```

Therefore, the above request is a valid request.