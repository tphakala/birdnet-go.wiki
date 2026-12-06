# BirdNET-Go Documentation

<!-- wiki-sync:managed -->
> **This page is generated.** It is published automatically from [`doc/wiki/index.md`](https://github.com/tphakala/birdnet-go/blob/main/doc/wiki/index.md) in the BirdNET-Go repository. Do not edit it here; changes are overwritten on the next sync. To propose a change, open a pull request against the source file.

Welcome to the BirdNET-Go documentation. This index will help you navigate through all available resources for installing, configuring, and using BirdNET-Go.

## Powered by BirdNET

BirdNET-Go is an independent project and is not BirdNET. It is powered by [BirdNET](https://birdnet.cornell.edu/) models developed by the [BirdNET team](https://github.com/birdnet-team) at the K. Lisa Yang Center for Conservation Bioacoustics at the Cornell Lab of Ornithology in collaboration with Chemnitz University of Technology.

## Getting Started

- [Frequently Asked Questions](FAQ) - Common questions, problems, and quick fixes
- [BirdNET-Go Guide](BirdNET-Go-Guide) - Overview and basic concepts
- [Installation Guide](installation) - Comprehensive installation instructions for all methods
- [AI Models and Classifiers](models) - Guide to BirdNET+ v3.0, Google Perch v2, BirdNET v2.4, bat models, and hardware sizing
- [Recommended Hardware](hardware) - Hardware recommendations for optimal performance
- [Ultrasonic Microphones](ultrasonic-microphones) - USB and XLR ultrasonic microphone options and audio interfaces for bat detection
- [Audio Formats](audio-formats) - Supported clip and input formats, recommendations, and ultrasonic bat settings

## Installation Methods

- [Docker Installation (Linux)](installation#recommended-method-installsh-linux) - Using the automated `install.sh` script
- [Docker Compose Installation](docker_compose_guide) - Setting up BirdNET-Go with Docker Compose or Portainer (host networking recommended for new installs)
- [Manual Docker Installation](installation#manual-docker-installation-advanced-linux-only) - Advanced Docker setup
- [Manual Binary Installation](installation#manual-binary-installation-all-platforms) - Windows, macOS, and Linux binary installation

**Note**: Docker images are available from both [GitHub Container Registry](https://github.com/tphakala/birdnet-go/pkgs/container/birdnet-go) and [Docker Hub](https://hub.docker.com/r/tphakala/birdnet-go).

## Advanced Features

- [External Media (USB, SD, File Shares)](external-media) - Mounting removable and network storage for import and backup
- [Detection Pipeline Architecture](detection-pipeline) - How audio flows through multi-model inference, filtering, and action dispatch
- [ONNX Runtime Installation](ONNX-Runtime-Installation) - Installing the default inference backend library for native/binary installs
- [OpenVINO Acceleration](OpenVINO-Acceleration) - Enabling Intel iGPU offload and OpenVINO CPU acceleration on containers and native installs
- [BirdNET Detection Pipeline](BirdNET-Go-Guide#birdnet-detection-pipeline) - Understanding how settings affect detections
- [BirdNET Range Filter](BirdNET-Go-Guide#birdnet-range-filter) - Location and time-based species filtering
- [Training a Custom Classifier](Training-a-Custom-Classifier) - Training and using a custom classifier model
- [Web Dashboard](BirdNET-Go-Guide#web-dashboard) - Using the visualization dashboard
- [Remote Internet Access](cloudflare_tunnel_guide) - Exposing BirdNET-Go to the internet securely
- [Weather Integration](BirdNET-Go-Guide#weather-integration) - Connecting to weather data providers
- [Audio Processing](BirdNET-Go-Guide#audio-processing) - Advanced audio processing capabilities
- [Deep Detection](BirdNET-Go-Guide#deep-detection) - Improving detection reliability
- [Live Audio Streaming](BirdNET-Go-Guide#live-audio-streaming) - Streaming audio from the web interface
- [Species-Specific Settings](BirdNET-Go-Guide#species-specific-settings) - Customized detection rules for specific species

## Integration & Security

- [Push Notifications](BirdNET-Go-Guide#push-notifications) - Discord, Telegram, Slack, and 20+ services
- [Discord Setup Guide](BirdNET-Go-Guide#discord-setup-guide) - Step-by-step Discord webhook configuration with rich embeds
- [MQTT Integration](BirdNET-Go-Guide#integration-options) - Connecting to IoT systems
- [BirdWeather API](BirdNET-Go-Guide#integration-options) - Sharing data with BirdWeather.com
- [Security Guide](security) - Authentication, TLS, OIDC/SSO, and hardening
- [Authentication](cloudflare_tunnel_guide#enabling-authentication) - Securing your BirdNET-Go instance
- [Cloudflare Tunnel Setup](cloudflare_tunnel_guide) - Detailed guide for secure internet access

## Privacy & Telemetry

- [Error Tracking & Telemetry](telemetry) - Optional privacy-first error tracking system
- [Privacy & Data Collection](telemetry-privacy) - Detailed privacy information and data protection
- [Telemetry Setup Guide](telemetry-setup) - Step-by-step configuration instructions

## Troubleshooting & Support

- [Frequently Asked Questions](FAQ) - Common questions, problems, and quick fixes
- [Database Doctor](Database-Doctor) - Diagnosing and repairing database issues
- [install.sh Troubleshooting](installation#troubleshooting-installsh) - Fixing installer failures (systemd, Docker access, WSL)
- [RTSP Troubleshooting](rtsp-troubleshooting) - Comprehensive guide for RTSP camera issues and configuration
- [Docker Troubleshooting](BirdNET-Go-Guide#docker-installation-troubleshooting) - Resolving common Docker issues
- [Support Script](BirdNET-Go-Guide#support-script) - Generating diagnostic information
- [Reporting Issues](BirdNET-Go-Guide#reporting-issues) - How to effectively report bugs

## Reference

- [Configuration Reference](configuration-reference) - Complete reference of every `config.yaml` setting with types and descriptions (auto-generated from source)
- [Non-Bird Species List](non-bird-species) - Complete list of non-bird species detected by BirdNET
- [Command Line Interface](BirdNET-Go-Guide#command-line-interface) - Available commands and options
- [Detection Pipeline Flow](BirdNET-Go-Guide#birdnet-detection-pipeline) - How settings interact and affect detection results
- [Range Filter Commands](BirdNET-Go-Guide#inspection-and-debugging) - CLI commands for inspecting range filter results
- [Supported Languages](BirdNET-Go-Guide#supported-languages-for-species-labels) - Language options for species labels
- [Log Rotation](BirdNET-Go-Guide#log-rotation) - Managing log files
- [Building from Source](building) - Compiling BirdNET-Go and setting up a development environment
