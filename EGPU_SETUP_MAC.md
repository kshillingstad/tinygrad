# Mac eGPU Setup Instructions for tinygrad

This guide walks you through setting up USB4/Thunderbolt eGPU support on macOS using tinygrad's custom driver extension (DEXT). This enables tinygrad to directly access AMD or NVIDIA GPUs connected via USB4/Thunderbolt.

## Supported Hardware

### NVIDIA GPUs (Ready to Try!)
- **Docks**: ADT-UT3G dock, Razer Core series (X, X Chroma, etc.)
- **GPUs**: Any RTX 30/40/50 series GPU
- **Driver**: Uses NVK (open-source Vulkan driver) via Mesa

### AMD GPUs  
- **Docks**: USB4/Thunderbolt eGPU enclosures (ADT-UT3G, Razer Core, etc.)
- **GPUs**: Compatible AMD GPUs
- **Driver**: Direct tinygrad AMD backend

## Prerequisites

- Mac with USB4/Thunderbolt ports
- **For NVIDIA**: ADT-UT3G dock or Razer Core + RTX 30/40/50 series GPU
- **For AMD**: USB4/Thunderbolt eGPU enclosure + compatible AMD GPU  
- macOS with Recovery Mode access
- Admin privileges on the system
- Homebrew installed (for NVIDIA setup)

## Important Notes

⚠️ **This procedure requires disabling specific System Integrity Protection (SIP) features** (kext and filesystem protection). This is a one-time setup that takes about 3 minutes to complete.

⚠️ **This is for external development/testing machines only** - do not perform on production systems you cannot afford to troubleshoot.

🎉 **Recent Updates (November 2025)**: The TinyGPU driver has received stability improvements including teardown crash fixes and proper DMA unmapping when clients close. These updates make the eGPU setup more reliable for development use.

## Step-by-Step Instructions

### Phase 1: Disable Specific SIP Protections

1. **Shut down your Mac completely**
   ```bash
   sudo shutdown -h now
   ```

2. **Boot into Recovery Mode**
   - **Intel Macs**: Hold `Cmd + R` while powering on
   - **Apple Silicon Macs**: Hold the power button until "Loading startup options" appears, then select "Options"

3. **Open Terminal in Recovery Mode**
   - Go to **Utilities > Terminal** from the menu bar

4. **Disable specific SIP protections**
   ```bash
   csrutil enable --without kext --without fs
   ```
   
   You should see: `Successfully configured System Integrity Protection.`
   
   > **Alternative**: If the above doesn't work, you can use full disable: `csrutil disable`

5. **Reboot to normal macOS**
   ```bash
   reboot
   ```

### Phase 2: Build and Install the tinygrad DEXT Driver

6. **Navigate to the tinygrad repository**
   ```bash
   cd /path/to/tinygrad
   ```

7. **Build the DEXT driver using Xcode**
   ```bash
   cd extra/usbgpu/tbgpu/installer
   
   # Open the Xcode project
   open TinyGPUDriverExtension.xcodeproj
   ```
   
   **In Xcode:**
   - Select the `TinyGPU` scheme (not the DEXT extension directly)
   - Set build target to "My Mac" 
   - Build the project (Cmd+B)
   - If successful, run the app (Cmd+R) to install the system extension

8. **Alternative: Command line build** (if you prefer terminal)
   ```bash
   # Build the app that contains the system extension
   xcodebuild -project TinyGPUDriverExtension.xcodeproj \
     -scheme TinyGPU \
     -configuration Release \
     -derivedDataPath ./build
   
   # Run the installer app
   ./build/Build/Products/Release/TinyGPU.app/Contents/MacOS/TinyGPU
   ```

9. **Approve the system extension**
   - The TinyGPU app will attempt to install the system extension
   - macOS will show a security dialog
   - Go to **System Settings > Privacy & Security > Security**
   - You should see a notification about blocked system extension
   - Click "Allow" next to the tinygrad extension (org.tinygrad.tinygpu.edriver)

10. **Verify installation**
    ```bash
    # Check that the extension is loaded
    systemextensionsctl list
    
    # Should show org.tinygrad.tinygpu.edriver as activated
    
    # Test basic driver functionality
    cd /path/to/tinygrad/extra/usbgpu/tbgpu
    python3 main.py
    ```

### Phase 3: GPU-Specific Setup

#### For NVIDIA GPUs (RTX 30/40/50 series):

9. **Install NVK compiler via Mesa**
   ```bash
   brew install tinymesa
   ```

#### For AMD GPUs:

9. **Verify AMD GPU detection**
   ```bash
   # AMD-specific detection will be handled by tinygrad's AMD backend
   system_profiler SPPCIDataType | grep -i amd
   ```

### Phase 4: Verification and Testing

10. **Verify the eGPU is detected**
    ```bash
    # Check if the eGPU appears in system information
    system_profiler SPUSBDataType | grep -A 10 -i gpu
    
    # Check for Thunderbolt devices
    system_profiler SPThunderboltDataType
    ```

#### For NVIDIA GPUs:

11. **Test NVIDIA eGPU with tinygrad**
    ```bash
    cd /path/to/tinygrad
    DEBUG=2 NV_NAK=1 NV=1 python3 test/test_tiny.py TestTiny.test_plus
    ```
    
    **Environment Variables Explained:**
    - `DEBUG=2`: Verbose debugging output
    - `NV_NAK=1`: Enable NVK (open-source Vulkan driver)
    - `NV=1`: Force NVIDIA backend

#### For AMD GPUs:

11. **Test AMD eGPU with tinygrad**
    ```bash
    cd /path/to/tinygrad
    python3 -c "
    from tinygrad import Tensor, Device
    print(f'Available devices: {Device._devices.keys()}')
    # Try to use the eGPU
    if any('GPU' in str(d).upper() for d in Device._devices.keys()):
        x = Tensor([1, 2, 3]).to('GPU')
        print(f'Successfully created tensor on GPU: {x}')
    else:
        print('No GPU devices detected')
    "
    ```

### Phase 5: Troubleshooting

12. **If the driver doesn't load properly**
    ```bash
    # Check system extension status
    systemextensionsctl list
    
    # Check kernel logs for driver messages
    sudo dmesg | grep -i tinygpu
    
    # Check system logs
    log show --predicate 'subsystem contains "com.tinygrad"' --last 1h
    ```

13. **If NVIDIA eGPU is not detected**
    ```bash
    # Verify eGPU dock connection (ADT-UT3G or Razer Core)
    system_profiler SPThunderboltDataType | grep -i -E "(adt|razer)"
    
    # Check if Mesa/NVK is properly installed
    brew list tinymesa
    
    # Test NVK directly
    vulkaninfo | grep -i driver
    ```

14. **If AMD eGPU is not detected**
    ```bash
    # Verify USB4/Thunderbolt connection
    ioreg -l | grep -i thunderbolt
    
    # Check for PCI devices
    system_profiler SPPCIDataType | grep -i amd
    ```

15. **Common Issues**
    
    **NVIDIA-specific:**
    - Ensure you have an RTX 30/40/50 series GPU (older GPUs may not work)
    - Verify your eGPU dock (ADT-UT3G or Razer Core) is properly connected and powered
    - Check that `tinymesa` installed correctly: `brew doctor`
    
    **AMD-specific:**
    - Verify eGPU enclosure supports your specific AMD GPU
    - Check power delivery to the GPU
    
    **Razer Core specific:**
    - Ensure Razer Core firmware is updated
    - Check that the GPU is properly seated in the Core
    - Verify Thunderbolt cable is USB4/TB3+ compatible
    
    **General:**
    - Ensure SIP protections are properly disabled: `csrutil status`
    - Try disconnecting and reconnecting the dock/enclosure
    - Check Activity Monitor for any tinygrad processes that might be interfering

### Phase 6: Docker Integration Testing (Experimental)

⚠️ **Note**: Docker support for tinygrad eGPUs is experimental and may not work due to the unique driver architecture. See `DOCKER_TESTING.md` for comprehensive testing procedures.

16. **Test Docker GPU Detection**
    
    Full Docker testing documentation is available in `DOCKER_TESTING.md`. Quick test:

    ```bash
    cd /path/to/tinygrad/docker-test
    
    # Run all test scenarios
    docker-compose up --build
    
    # View results
    docker-compose logs
    ```

17. **Analyze results** (see `DOCKER_TESTING.md` for detailed analysis)
    - **Success**: nvidia-smi shows eGPU details
    - **Partial**: Vulkan devices detected but no NVIDIA runtime
    - **Failure**: No GPU detection (expected for now)

If you just want to test NVIDIA eGPU support quickly:

```bash
# 1. Disable SIP (in Recovery Mode)
csrutil enable --without kext --without fs

# 2. Install driver (after reboot)
cd /path/to/tinygrad/extra/usbgpu/tbgpu
# Follow build instructions in this directory

# 3. Install NVK compiler
brew install tinymesa

# 4. Test with your ADT-UT3G dock or Razer Core + RTX GPU
DEBUG=2 NV_NAK=1 NV=1 python3 test/test_tiny.py TestTiny.test_plus
```

## Re-enabling SIP Protections (Optional)

If you need to re-enable full SIP protection later:

1. Boot into Recovery Mode (same as steps 1-2 above)
2. Open Terminal in Recovery Mode  
3. Run: `csrutil enable`
4. Reboot: `reboot`

⚠️ **Note**: Re-enabling full SIP will disable the custom driver and eGPU functionality.

## Philosophy Behind This Approach

This setup bypasses Apple's entitlement system because:

- **Open Source Ethos**: Distributing a signed driver would prevent users from fixing issues themselves
- **Engineering Overhead**: Apple's requirements would force unnecessary shim processes 
- **Developer Accessibility**: The current entitlement process creates barriers that leave hardware (like the ANE) unused

By disabling SIP once, developers get full control over their hardware without ongoing Apple gatekeeping.

## Support

If you encounter issues:
1. Check the troubleshooting steps above
2. Verify your eGPU hardware is properly connected
3. Ensure you're using a compatible USB4/Thunderbolt eGPU enclosure
4. File issues in the tinygrad repository with relevant log output

---

*This is a one-time setup. Once configured, your eGPU will work with tinygrad until you re-enable SIP or update macOS (which may require repeating these steps).*