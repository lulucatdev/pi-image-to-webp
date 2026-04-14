---
name: image-to-webp
description: Convert images (PNG, JPG, etc.) to WebP format for web optimization. Use when optimizing images for web, reducing image file sizes, or converting to WebP format.
---

# Image to WebP Conversion

Use the `image-to-webp` CLI tool to convert images to WebP format.

## Basic Usage

```bash
image-to-webp <input-image>
```

Output defaults to input filename with `.webp` extension in the same directory.

## Options

| Flag | Description |
|------|-------------|
| `-output <path>` | Custom output path |
| `-quality <1-100>` | WebP quality (default: 80) |
| `-width <px>` | Output width (0 = auto) |
| `-height <px>` | Output height (0 = auto) |
| `-min-size <px>` | Minimum dimension (default: 800) |
| `-avatar` | Generate 300x300 avatar, center-cropped |

## Examples

```bash
# Basic conversion
image-to-webp photo.png

# Custom output path
image-to-webp photo.png -output /path/to/output.webp

# High quality
image-to-webp photo.jpg -quality 95

# Resize to specific width
image-to-webp large.png -width 1200

# Generate avatar
image-to-webp profile.jpg -avatar
```

## After Conversion

Update all references from the original format to `.webp`.
