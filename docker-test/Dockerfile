# Multi-stage build for GPU detection testing
FROM nvidia/cuda:12.6-runtime-ubuntu24.04 as nvidia-base

# Install basic utilities
RUN apt-get update && apt-get install -y \
    nvidia-utils-535 \
    vulkan-tools \
    mesa-vulkan-drivers \
    python3 \
    python3-pip \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install tinygrad
RUN pip3 install tinygrad

FROM nvidia-base as gpu-tester

# Copy test script
COPY <<EOF /test-gpu.py
#!/usr/bin/env python3
import subprocess
import sys
import os

def run_command(cmd, description):
    """Run a command and capture output"""
    print(f"\n=== {description} ===")
    try:
        result = subprocess.run(cmd, shell=True, capture_output=True, text=True, timeout=30)
        print(f"Exit code: {result.returncode}")
        if result.stdout:
            print("STDOUT:")
            print(result.stdout)
        if result.stderr:
            print("STDERR:")  
            print(result.stderr)
        return result.returncode == 0
    except subprocess.TimeoutExpired:
        print("Command timed out")
        return False
    except Exception as e:
        print(f"Error running command: {e}")
        return False

def main():
    print("=== Docker eGPU Detection Test ===")
    print(f"Running as user: {os.getuid()}")
    print(f"Environment variables:")
    for key in sorted(os.environ.keys()):
        if any(x in key.upper() for x in ['CUDA', 'NVIDIA', 'GPU', 'NV', 'VULKAN']):
            print(f"  {key}={os.environ[key]}")
    
    tests = [
        ("ls -la /dev/nvidia* 2>/dev/null || echo 'No /dev/nvidia* devices found'", 
         "Check NVIDIA device files"),
        ("ls -la /dev/dri/ 2>/dev/null || echo 'No /dev/dri/ found'", 
         "Check DRI devices"),
        ("ls -la /dev/*gpu* 2>/dev/null || echo 'No GPU devices found'", 
         "Check GPU device files"),
        ("nvidia-smi", "NVIDIA System Management Interface"),
        ("vulkaninfo --summary", "Vulkan device information"),
        ("python3 -c \"import os; print('CUDA_VISIBLE_DEVICES:', os.environ.get('CUDA_VISIBLE_DEVICES', 'Not set'))\"",
         "Check CUDA visibility"),
        ("python3 -c \"from tinygrad import Device; print('Available devices:', list(Device._devices.keys()))\"",
         "Tinygrad device detection"),
        ("DEBUG=2 NV_NAK=1 NV=1 python3 -c \"from tinygrad import Device; Device('NV'); print('NVIDIA backend works')\"",
         "Tinygrad NVIDIA backend test"),
    ]
    
    results = []
    for cmd, desc in tests:
        success = run_command(cmd, desc)
        results.append((desc, success))
    
    print("\n=== SUMMARY ===")
    for desc, success in results:
        status = "✅ PASS" if success else "❌ FAIL"
        print(f"{status}: {desc}")
    
    # Exit with success if any GPU-related test passed
    gpu_tests = [r for r in results if any(x in r[0].lower() for x in ['nvidia', 'vulkan', 'tinygrad'])]
    any_gpu_success = any(r[1] for r in gpu_tests)
    
    if any_gpu_success:
        print("\n🎉 Some GPU functionality detected!")
        sys.exit(0)
    else:
        print("\n❌ No GPU functionality detected")
        sys.exit(1)

if __name__ == "__main__":
    main()
EOF

RUN chmod +x /test-gpu.py

# Set environment for tinygrad
ENV DEBUG=2
ENV NV_NAK=1 
ENV NV=1

CMD ["/test-gpu.py"]