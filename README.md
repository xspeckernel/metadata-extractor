# Metadata Extractor

File metadata extraction and analysis for documents, images, and archives.

## Features

- **Image Metadata** - EXIF, GPS, XMP, IPTC, camera info, software
- **Document Metadata** - PDF, DOCX, XLSX, PPTX properties
- **Media Metadata** - Video/audio codecs, duration, resolution (via ffprobe)
- **Hash Calculation** - MD5, SHA1, SHA256
- **Archive Support** - ZIP, RAR, 7Z, TAR, GZIP
- **Executable Analysis** - PE header info

## Installation

```bash
pip install metadata-extractor
```

System dependencies:
- `exiftool` - For comprehensive metadata extraction
- `ffprobe` - For video/audio metadata (part of ffmpeg)

Or from source:

```bash
git clone https://github.com/username/metadata-extractor
cd metadata-extractor
pip install -e .
```

## Usage

```bash
# Single file
metadata-extractor document.pdf

# Batch
metadata-extractor *.jpg *.pdf -o results.json

# Output formats
metadata-extractor image.jpg -f json
metadata-extractor image.jpg -f csv
```

## Output Example

```json
{
  "file_path": "photo.jpg",
  "file_type": "image",
  "mime_type": "image/jpeg",
  "size": 2048576,
  "hashes": {
    "md5": "...",
    "sha256": "..."
  },
  "exif": {
    "Make": "Canon",
    "Model": "EOS R5",
    "DateTime": "2024:01:15 14:30:00"
  },
  "gps": {"latitude": 37.7749, "longitude": -122.4194},
  "software": ["Adobe Photoshop 24.0"],
  "timestamps": {
    "created": "2024-01-15T14:30:00",
    "modified": "2024-01-15T14:30:00"
  }
}
```

## License

MIT
