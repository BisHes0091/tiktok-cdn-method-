# BisX
## TikTok CDN HLS Mirroring & Image Processing Security Research

**Language:** Go (Golang)  
**Project Type:** Security Research / Proof of Concept  
**Research Areas:** Image Processing, File Format Validation, CDN Behavior, HLS  
**Status:** Experimental Research

## Overview

BisX is an independent security research project investigating image-processing behavior in TikTok Ads Manager and its potential implications for CDN content delivery.

The research focuses on image upload validation, server-side normalization, PNG container structure, trailing binary data, and the consistency of stored and delivered media representations.

The central research question is:

**Does the upload pipeline consistently normalize the complete contents of an image file?**

## Research Objectives

- Investigate image upload validation and server-side normalization.
- Analyze PNG container structures and trailing data.
- Compare decoded image content with stored binary representations.
- Examine CDN content delivery behavior.
- Investigate HLS playlist processing and media-segment management.

## Potential Security Concern

### Investigated Upload Endpoint

`POST /mi/api/v2/i18n/material/image/upload/`

The research investigates whether image-processing behavior differs depending on uploaded creative dimensions.

Dimensions under investigation:

| Width | Height |
|---:|---:|
| 640 | 640 |
| 1280 | 720 |
| 720 | 1280 |

A potential concern is that dimension-compatible images may follow a different processing path from images requiring resizing.

If complete-file normalization is inconsistent, unexpected binary content could potentially survive processing.

This behavior has not been established as a confirmed vulnerability.

## Potential CWE Classifications

| CWE | Description |
|---|---|
| CWE-434 | Unrestricted Upload of File with Dangerous Type |
| CWE-436 | Interpretation Conflict |

These are potential classifications, not confirmed findings.

## Architecture

```text
BisX/
├── main.go
├── polyglot.go
├── tiktok.go
├── session.go
├── mirror.go
├── go.mod
└── README.md
```

| File | Responsibility |
|---|---|
| main.go | HTTP API and application entry point |
| polyglot.go | PNG container analysis |
| tiktok.go | Authorized upload integration |
| session.go | Authentication-session management |
| mirror.go | HLS playlist processing |
| go.mod | Go dependencies |

## Deployment Structure

```text
/opt/bisx/
├── bisx
└── session.txt

/var/lib/bisx/
└── playlists/

/var/log/bisx/
├── service.log
└── mirror-debug.log
```

## Service Characteristics

- Standalone compiled Go executable.
- HTTP API interface.
- Persistent background service.
- Independent job execution.
- Configurable concurrency.
- Per-job progress reporting.
- Playlist generation.
- Structured error reporting.
- Systemd-compatible deployment.

## HTTP API

### Health Check

`GET /health`

Example response:

```json
{
  "ok": true,
  "session_ready": true,
  "session_message": "ready"
}
```

### Submit Mirror Job

`POST /submit/mirror`

Example request:

```json
{
  "playlist_url": "https://example.com/master.m3u8",
  "concurrency": 8
}
```

Example response:

```json
{
  "ok": true,
  "job_id": "job_123456",
  "status": "queued"
}
```

### Job Status

`GET /status/{jobID}`

Provides:

- Job identifier.
- Processing status.
- Completed task count.
- Total task count.
- Error information.
- Generated playlist metadata.
- Processing duration.

### Playlist Access

`GET /playlists/{jobID}/{file}`

Supported output files:

```text
master.m3u8
video.m3u8
audio.m3u8
```

### Upload Research Interface

`POST /upload/segment/`

Represents the binary-upload research interface for controlled, explicitly authorized testing.

## HLS Processing

BisX investigates HLS playlist structures and media-segment handling.

Supported directives under investigation:

- `#EXT-X-MAP`
- `#EXT-X-BYTERANGE`
- `#EXTINF`
- `#EXT-X-MEDIA`
- `#EXT-X-STREAM-INF`

Research areas:

- Master playlist parsing.
- Video rendition identification.
- Alternate audio rendition handling.
- Initialization segment metadata.
- Segment-duration preservation.
- Byte-range metadata handling.
- Playlist consistency.
- Standard HLS player compatibility.

## PNG Container Research

PNG files consist of a signature followed by structured chunks.

The `IEND` chunk marks the end of the PNG image datastream.

Successful image decoding does not necessarily establish that the entire file contains exclusively valid image data.

BisX investigates:

- Complete-file validation.
- Unexpected trailing data.
- Image re-encoding behavior.
- Stored object integrity.
- Differences between submitted and delivered representations.

## Security Considerations

### Image Processing

- Decode and re-encode uploaded images server-side.
- Validate complete file structures.
- Reject unexpected trailing content.
- Apply strict file-size restrictions.
- Validate actual content rather than trusting extensions.
- Normalize images before CDN distribution.

### CDN Delivery

- Verify stored object integrity.
- Apply appropriate content types.
- Avoid unintended content interpretation.
- Compare upload and delivery representations.

### HLS Processing

- Validate playlist references.
- Restrict access to authorized resources.
- Prevent path traversal.
- Enforce processing limits.
- Handle malformed playlists safely.
- Apply network timeouts and resource limits.

### Service Security

- Protect authentication-session material.
- Restrict sensitive API operations.
- Avoid exposing credentials in logs.
- Implement job ownership and access controls.
- Validate externally supplied URLs.
- Prevent unintended internal network access.

## Research Status

BisX is an experimental proof-of-concept project.

The described behavior represents research observations and hypotheses, not independently verified findings about current TikTok infrastructure.

Different upload paths may use different processing implementations, and CDN behavior may vary depending on storage and delivery configuration.

No security impact should be considered confirmed without reproducible evidence.

## Responsible Research

BisX is intended for:

- File-format security research.
- Image-processing pipeline analysis.
- Authorized upload testing.
- CDN behavior research.
- HLS compatibility investigation.
- Defensive security engineering.

The project is not affiliated with, endorsed by, or maintained by TikTok.

All third-party testing must be explicitly authorized and comply with applicable laws and platform policies.

## Conclusion

BisX explores the intersection of image-processing pipelines, binary file validation, CDN content delivery, and HLS media infrastructure.

Its central research question concerns the consistency of media normalization across upload, storage, and delivery stages.

**A successfully decoded image is not necessarily a completely validated file.**

Reliable media-upload systems should validate complete inputs, normalize content server-side, and verify the representation ultimately stored and distributed.

---

**BisX — Image Processing, CDN Behavior & HLS Security Research**

*Independent research project. Experimental implementation. Authorized testing only.*
