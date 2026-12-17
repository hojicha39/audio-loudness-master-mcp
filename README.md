# Audio Loudness Normalizer (EBU R128), Silence Trimmer & Delivery Master MCP

[![Apify Store](https://img.shields.io/badge/Apify%20Store-Published-00C853?logo=apify)](https://apify.com/alpery/audio-loudness-master-mcp)
[![MCP Remote](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue)](https://mcp.apify.com/?tools=alpery/audio-loudness-master-mcp)
[![License: MIT](https://img.shields.io/badge/Docs%20License-MIT-yellow.svg)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-audio-loudness-master-mcp-2dd715bc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-audio-loudness-master-mcp-2dd715bc)


Deterministic **FFmpeg Two-Pass EBU R128 Audio Loudness Normalizer (LUFS / True Peak), Dead-Air Silence Trimmer, Voice Cleanup & Multi-Format Delivery Exporter** exposed as a hosted remote **Model Context Protocol (MCP)** server and REST API on Apify.

Companion to [Video QC, EBU R128 Loudness & Contact Sheet MCP](https://apify.com/alpery/video-qc-loudness-mcp) — audit first, then auto-master to exact platform targets in one AI agent / n8n workflow.

- **Apify Store Page:** https://apify.com/alpery/audio-loudness-master-mcp
- **Remote MCP Endpoint:** `https://mcp.apify.com/?tools=alpery/audio-loudness-master-mcp`

## Quick Connect (MCP)

```bash
claude mcp add --transport http audio-loudness-master "https://mcp.apify.com/?tools=alpery/audio-loudness-master-mcp"
```

```json
{
  "mcpServers": {
    "audio-loudness-master": {
      "url": "https://mcp.apify.com/?tools=alpery/audio-loudness-master-mcp"
    }
  }
}
```

## Presets & Capabilities
- **6 Built-in Loudness Standards:** `youtube_tiktok_reels` (-14 LUFS), `podcast_stereo` (-16 LUFS), `podcast_mono` (-19 LUFS), `broadcast_ebu_r128` (-23 LUFS), `broadcast_atsc_a85` (-24 LUFS), `spotify_music` (-14 LUFS), plus `custom`.
- **Two-Pass Linear Loudnorm + Verification:** measures before/after Integrated LUFS and True Peak dBTP with verified `compliant: true/false`.
- **Dead-Air Silence Trimmer + Voice Cleanup:** strips awkward pauses while preserving natural breath padding (`keepPaddingSec`) + optional `light`/`medium`/`strong` highpass/denoise/compressor cleanup.
- **Multi-Format Export:** `mp3`, `wav`, `m4a`, `opus`, `flac`, and `mp4_video_copy` (remasters MP4 audio without re-encoding video!).

- **Glama Connector:** https://glama.ai/mcp/connectors/com.apify.mcp/audio-loudness-normalizer-ebu-r128-silence-trimmer-and-master
