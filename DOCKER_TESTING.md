# Docker eGPU Testing Guide

This document describes the Docker testing infrastructure for validating tinygrad eGPU support in containerized environments. These tests help determine if eGPUs connected via the TinyGPU driver can be accessed from within Docker containers.

## Overview

⚠️ **Important**: Docker support for tinygrad eGPUs is **experimental** and may not work due to the unique TinyGPU driver architecture. Traditional Docker GPU passthrough methods assume standard NVIDIA/AMD drivers, but tinygrad uses a custom macOS system extension (DEXT).

## Prerequisites

1. **Completed eGPU Setup**: Follow `EGPU_SETUP_MAC.md` first to install and configure your eGPU
2. **Docker Desktop**: Install Docker Desktop for Mac
3. **eGPU Connected**: Ensure your eGPU (ADT-UT3G dock, Razer Core, etc.) is connected and working with tinygrad
4. **SIP Disabled**: System Integrity Protection must be configured as described in the main setup guide

## Test Infrastructure

The Docker test infrastructure includes three complementary testing approaches:

### 1. **Comprehensive GPU Detection Test** (`gpu-test`)
- **Base Image**: `nvidia/cuda:12.6-runtime-ubuntu24.04`
- **Purpose**: Full GPU detection analysis with detailed logging
- **Features**: NVIDIA utils, Vulkan tools, Mesa drivers, tinygrad testing

### 2. **Minimal Detection Test** (`gpu-test-minimal`) 
- **Base Image**: `python:3.11`
- **Purpose**: Lightweight test for basic device detection
- **Features**: Simple device enumeration and tinygrad backend testing

### 3. **NVIDIA Runtime Test** (`gpu-test-nvidia-runtime`)
- **Base Image**: `nvidia/cuda:12.6-runtime-ubuntu24.04` 
- **Purpose**: Test with Docker's NVIDIA runtime (if available)
- **Features**: Native nvidia-smi testing with NVIDIA container runtime

## File Structure

```
docker-test/
├── Dockerfile              # Multi-stage build with comprehensive GPU testing
├── docker-compose.yml      # Three test services configuration
└── [this documentation]
```

## Running the Tests

### Quick Test All Scenarios

```bash
cd /path/to/tinygrad/docker-test

# Run all three test scenarios
docker-compose up --build

# View results
docker-compose logs
```

### Individual Test Scenarios

#### 1. Comprehensive Test
```bash
# Build and run full GPU detection
docker-compose up --build gpu-test

# Manual run with custom options
docker build -t tinygrad-gpu-test .
docker run --rm \
  --device /dev/dri \
  --device /dev/vulkan \
  -v /dev:/dev \
  --privileged \
  tinygrad-gpu-test
```

#### 2. Minimal Test
```bash
# Quick basic detection test
docker-compose up gpu-test-minimal

# Manual minimal test
docker run -it --rm \
  --device /dev/dri:/dev/dri \
  -v /dev:/dev \
  --privileged \
  python:3.11 bash -c "
    pip install tinygrad &&
    python3 -c 'from tinygrad import Device; print(\"Devices:\", list(Device._devices.keys()))'
  "
```

#### 3. NVIDIA Runtime Test
```bash
# Test with NVIDIA container runtime (if Docker configured for GPU)
docker-compose up gpu-test-nvidia-runtime

# Manual NVIDIA runtime test
docker run --rm --runtime=nvidia \
  -e NVIDIA_VISIBLE_DEVICES=all \
  nvidia/cuda:12.6-runtime-ubuntu24.04 \
  nvidia-smi
```

## Expected Results

### ✅ Success Scenarios

**Full Success** (unlikely but possible):
- `nvidia-smi` shows eGPU details
- Vulkan devices detected
- Tinygrad NVIDIA backend initializes successfully

**Partial Success** (more likely):
- Some device files detected in `/dev/`
- Tinygrad detects CPU backend but not NVIDIA
- Vulkan tools show some GPU information

### ❌ Expected Failure Scenarios

**Complete Failure** (most likely currently):
- No GPU devices detected
- Tinygrad only shows CPU backend  
- nvidia-smi fails or shows no devices

> **Why Failures Are Expected**: The TinyGPU driver creates custom device interfaces that standard Docker GPU passthrough may not recognize. Container isolation may prevent access to the macOS system extension.

## Test Output Analysis

### Device Detection Checks

The tests check for these device files:
```bash
/dev/nvidia*        # Standard NVIDIA device files
/dev/dri/           # Direct Rendering Infrastructure
/dev/*gpu*          # Generic GPU devices
/dev/vulkan/        # Vulkan API devices
/dev/tinygpu0       # TinyGPU custom devices (theoretical)
```

### Tinygrad Backend Detection

Look for these backends in tinygrad output:
```python
# Expected successful detection:
Available devices: ['NV', 'CPU']

# Expected current state:
Available devices: ['CPU']
```

### Environment Variables

Tests use these key variables:
- `DEBUG=2`: Verbose tinygrad debugging
- `NV_NAK=1`: Enable NVK (open-source Vulkan driver)  
- `NV=1`: Force NVIDIA backend
- `NVIDIA_VISIBLE_DEVICES=all`: Docker NVIDIA runtime

## Advanced Testing

### Interactive Debugging

```bash
# Enter container for manual testing
docker run -it --rm \
  --device /dev/dri \
  $(find /dev -name "*gpu*" -exec echo --device {} \;) \
  $(find /dev -name "*nvidia*" -exec echo --device {} \;) \
  $(find /dev -name "*vulkan*" -exec echo --device {} \;) \
  --privileged \
  python:3.11 bash

# Inside container:
pip install tinygrad
DEBUG=2 NV_NAK=1 NV=1 python3 -c "
from tinygrad import Device
print('Available devices:', list(Device._devices.keys()))
try:
    Device('NV')
    print('✅ NVIDIA backend works!')
except Exception as e:
    print(f'❌ NVIDIA backend failed: {e}')
"
```

### Custom Device Detection

```bash
# Test specific device mounting
docker run --rm -v /dev:/host-dev \
  python:3.11 bash -c "
    echo 'Host /dev contents:'
    ls -la /host-dev | grep -E '(gpu|nvidia|dri|vulkan|tinygpu)'
    echo 'Container /dev contents:'
    ls -la /dev | grep -E '(gpu|nvidia|dri|vulkan|tinygpu)'
  "
```

## Troubleshooting

### Common Issues

**1. Permission Denied**
```bash
# Solution: Use --privileged flag
docker run --privileged [rest of command]
```

**2. Device Not Found** 
```bash
# Check which devices exist on host
ls -la /dev | grep -E "(gpu|nvidia|dri|vulkan|tinygpu)"

# Mount only existing devices
docker run --device /dev/dri:/dev/dri [...]
```

**3. Docker Desktop GPU Support**
- Enable "Use GPU for Docker Desktop" in Docker Desktop settings
- Install NVIDIA Container Runtime if using NVIDIA GPU

### Validation Steps

1. **Verify eGPU works on host**:
   ```bash
   cd /path/to/tinygrad
   DEBUG=2 NV_NAK=1 NV=1 python3 test/test_tiny.py TestTiny.test_plus
   ```

2. **Check Docker can see host devices**:
   ```bash
   docker run --rm -v /dev:/host-dev alpine ls -la /host-dev | grep gpu
   ```

3. **Test basic container GPU access**:
   ```bash
   docker run --rm --device /dev/dri --privileged alpine ls -la /dev/
   ```

## Future Improvements

### Potential Solutions

**TinyGPU Container Integration**:
- Custom container runtime for TinyGPU devices
- User-space driver proxy for container access
- Device plugin for Kubernetes/Docker integration

**Alternative Approaches**:
- SSH/network-based GPU access from containers
- Host-based tinygrad execution with container scheduling
- Custom device mounting strategies

### Contributing

If you achieve success with container GPU access:

1. Document your exact setup and device configuration
2. Capture logs showing successful GPU detection
3. Note any specific Docker/container runtime versions
4. Submit findings to help improve container integration

## Implementation Details

### Dockerfile Breakdown

The test Dockerfile includes:
- **Multi-stage build** for clean image layers
- **Comprehensive test script** with timeout handling
- **All major GPU detection tools** (nvidia-smi, vulkaninfo, etc.)
- **Tinygrad installation** and backend testing
- **Detailed logging** for debugging

### Docker Compose Services

Each service tests different aspects:
- **gpu-test**: Full feature detection with all device mounts
- **gpu-test-minimal**: Lightweight detection for basic validation
- **gpu-test-nvidia-runtime**: Standard NVIDIA GPU passthrough testing

This multi-pronged approach helps identify which (if any) container GPU access methods work with the TinyGPU driver architecture.

---

**Last Updated**: November 2025 (aligned with TinyGPU driver stability improvements)

**Status**: Experimental - container GPU access not yet confirmed working with TinyGPU driver