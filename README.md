BisX — TikTok CDN HLS Mirroring Research
Overview

BisX is a research project investigating image-processing behavior in TikTok Ads Manager and its implications for CDN content handling.

The project explores a potential inconsistency in TikTok's image-upload pipeline where certain image dimensions may bypass normal server-side image re-encoding.

This behavior raises an interesting security concern: image files can contain additional data beyond their standard image representation, and systems that validate images without normalizing their contents may unintentionally preserve that data.

Research Summary
Potential Vulnerability

The investigated endpoint is:

POST /mi/api/v2/i18n/material/image/upload/

The observed behavior suggests that images matching certain creative dimensions may be handled differently from images requiring resizing.

The dimensions investigated include:

640 × 640
1280 × 720
720 × 1280

PNG files can contain data after their IEND chunk. Conventional PNG decoders generally ignore this trailing data, meaning the visible image and the underlying file contents can have different interpretations.

This creates a potential discrepancy between image validation and file storage.

Security Implications

The research investigates the possibility of:

Inconsistent server-side image normalization.
Preservation of unexpected trailing binary data.
Differences between image validation and stored file contents.
Unexpected content delivery behavior through third-party CDN infrastructure.

Potential vulnerability classifications:

CWE-434 — Unrestricted Upload of File with Dangerous Type.
CWE-436 — Interpretation Conflict.
BisX Architecture

BisX is organized into several independent components.

Project Structure
text
BisX/
├── main.go
├── polyglot.go
├── tiktok.go
├── session.go
├── mirror.go
├── go.mod
└── README.md

Component Overview
File	Responsibility
main.go	HTTP API and application entry point
polyglot.go	PNG container research and file-format analysis
tiktok.go	Upload integration and response handling
session.go	Authentication-session management
mirror.go	HLS playlist processing and segment management
Service Architecture

BisX uses a Go-based HTTP service architecture.

The service is designed to remain running independently of individual jobs, allowing API clients to submit and monitor research tasks.

The intended deployment layout is:

text
/opt/bisx/
├── bisx
└── session.txt

/var/lib/bisx/
└── playlists/

/var/log/bisx/
├── service.log
└── mirror-debug.log

Service Characteristics
Standalone compiled Go binary.
HTTP API interface.
Persistent job state.
Independent job processing.
Configurable concurrency.
Per-job progress reporting.
Playlist generation.
Systemd-compatible deployment.
API Reference
GET /health

Returns service health and session readiness information.

Example response:

json
{
  "ok": true,
  "session_ready": true,
  "session_message": "ready"
}

POST /submit/mirror

Accepts an HLS playlist-processing request.

Example request:

json
{
  "playlist_url": "https://example.com/master.m3u8",
  "concurrency": 8
}


Returns a job identifier for subsequent progress monitoring.

GET /status/{jobID}

Returns the current state of a submitted job.

The response includes:

Job identifier.
Processing status.
Completed task count.
Total task count.
Error information.
Generated playlist metadata.
Processing duration.
GET /playlists/{jobID}/{file}

Provides access to generated playlist files.

Supported playlist types:

master.m3u8
video.m3u8
audio.m3u8
Upload Research Interface

POST /upload/segment/

This endpoint represents the binary-upload component investigated by the project. Testing should use controlled infrastructure and explicitly authorized environments.

HLS Processing

BisX investigates the relationship between HLS media segmentation and HTTP byte-range delivery.

The HLS format supports referencing portions of larger resources using byte ranges.

Relevant playlist directives include:

#EXT-X-MAP
#EXT-X-BYTERANGE
#EXTINF
#EXT-X-MEDIA
#EXT-X-STREAM-INF

The project also examines:

Master playlist parsing.
Alternate audio rendition selection.
Video and audio playlist separation.
Initialization segment handling.
Segment-duration preservation.
Standard HLS player compatibility.

The intended output format follows conventional HLS playlist specifications.

PNG Container Research

PNG files consist of a signature followed by structured chunks.

The IEND chunk marks the end of the PNG image datastream.

This research examines how different image-processing systems handle additional data following that marker.

An important distinction is that a file being successfully decoded as an image does not necessarily establish that its entire contents consist exclusively of image data.

For secure upload implementations, validation should cover the complete stored object rather than relying exclusively on successful image decoding.

Security Considerations

BisX highlights several important security practices for platforms accepting uploaded media:

Decode and re-encode uploaded images server-side.
Validate the complete file structure.
Reject unexpected trailing data.
Normalize uploaded content before CDN distribution.
Avoid treating successful image decoding as proof of file safety.
Apply upload-size and content-type restrictions.
Use controlled security testing environments.
Research Status

BisX is a proof-of-concept research project.

The behavior described here is based on observations and has not been independently established at large scale.

The project should not be interpreted as confirmation that the behavior remains present in current TikTok infrastructure.

Disclaimer

BisX is intended for security research, file-format analysis, and authorized testing.

The project is not affiliated with, endorsed by, or maintained by TikTok.

Users are responsible for ensuring that their testing activities comply with applicable laws, platform terms, content rights, and authorization requirements.

Project: BisX
Language: Go
Primary Research Area: Image Upload Processing / CDN Behavior / HLS
Project Type: Proof of Concept
