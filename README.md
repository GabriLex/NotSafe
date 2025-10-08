# NotSafe - Batch Malware (Educational Purpose Only)

```
     dBBBBb  dBBBBP dBBBBBBP.dBBBBP dBBBBBb     dBBBBP dBBBP 
        dBP dBP.BP          BP           BB                  
   dBP dBP dBP.BP    dBP    `BBBBb   dBP BB   dBBBP  dBBP    
  dBP dBP dBP.BP    dBP        dBP  dBP  BB  dBP    dBP      
 dBP dBP dBBBBP    dBP    dBBBBP'  dBBBBBBB dBP    dBBBBP    
```

## ⚠️ EXTREME WARNING

**This script is designed for EDUCATIONAL and RESEARCH purposes ONLY. It will make your system COMPLETELY VULNERABLE to malware and security threats. Use only in isolated test environments.**

## 📋 Script Information

- **Title**: NotSafe
- **Author**: gabriled
- **Version**: 1.0
- **Category**: Batch Malware (Educational)
- **Target**: Windows 10 (22H2) - Windows 11 (25H2)
- **Mode**: Offensive
- **Requirements**: Administrator privileges

## 🚨 IMPORTANT WINDOWS 11 25H2 LIMITATION

**🔒 Windows Defender Offline Protection Cannot Be Disabled**

On Windows 11 25H2 systems, this script **cannot completely disable Windows Defender's offline detection capabilities**. Microsoft has hardened the security architecture in recent versions, making core protection mechanisms more resilient to tampering.

### What Still Remains Active:
- **Offline Scan Capability**: Windows Defender can still perform offline malware scans
- **Core Protection Services**: Some underlying security services persist
- **Tamper Protection**: Enhanced protection against security modifications
- **Secure Boot Integration**: Boot-time protection remains partially active

### What Gets Disabled:
- Real-time protection
- Cloud-based protection
- Behavior monitoring
- Network protection
- Most user-interface components
- Scheduled scanning

## 🚨 What This Script Does

This batch script systematically disables multiple Windows security features and system protections:

### Security Features Disabled:
- **Windows Defender** (Complete disable including real-time protection, tamper protection, cloud protection)
- **Windows Firewall** (All profiles disabled)
- **User Account Control (UAC)** (Completely disabled)
- **BitLocker Encryption** (Disabled with fake recovery key)
- **SmartScreen Filter** (Disabled for all applications)
- **Windows Hello** (Biometric authentication disabled)
- **Secure Boot & TPM** (Boot security features disabled)

### Network Security Compromised:
- **HTTPS/TLS** (TLS 1.2 disabled)
- **Secure DNS** (Disabled, sets to Google DNS)
- **VPN/SSH/RDP** (Remote connections disabled)
- **Wi-Fi Security** (Encryption disabled, open authentication)

### System Protections Removed:
- **Windows Recovery Environment** (WinRE disabled)
- **Windows Update** (Update services disabled)
- **Password Policies** (Security requirements removed)
- **Application Controls** (PowerShell, CMD, Control Panel restricted)
- **Task Manager & Registry Editor** (Disabled)
- **System Restore** (Disabled)

### Additional Vulnerabilities:
- **USB Autoplay** (Re-enabled for autorun attacks)
- **Microsoft Account** (Disabled)
- **Event Logging** (Security event logging disabled)
- **Error Reporting** (Disabled)

## 🔒 Safety Precautions

### BEFORE RUNNING:
1. **Use a virtual machine** (VMware, VirtualBox, Hyper-V)
2. **Create a system snapshot** for easy restoration
3. **Disconnect from the internet** and local networks
4. **Ensure no important data** is on the test system
5. **Verify isolation** from production environments

### RECOVERY OPTIONS:
- Restore from VM snapshot
- Use Windows Recovery Media
- Perform system reset/reinstall
- Use third-party recovery tools

## 🛡️ Intended Use Cases

- **Security Research**: Studying malware behavior and propagation
- **Educational Purposes**: Learning about Windows security mechanisms
- **Penetration Testing**: Testing security monitoring and response
- **Academic Studies**: Understanding system vulnerabilities

## ⚠️ Legal and Ethical Notice

**THIS SOFTWARE IS PROVIDED FOR EDUCATIONAL USE ONLY. USERS BEAR FULL RESPONSIBILITY FOR ANY DAMAGE CAUSED BY MISUSE.**

- Do not use on systems you don't own
- Do not use for malicious purposes
- Comply with local laws and regulations
- Use only in authorized test environments

## 🚑 Emergency Recovery

If accidentally run on a production system:
1. Immediately disconnect from networks
2. Boot from Windows installation media
3. Use System Restore or Recovery options
4. Consider complete OS reinstallation
5. Scan with offline antivirus tools

## 📝 Technical Details

The script uses:
- Registry modifications (`reg add`)
- System configuration commands (`netsh`, `bcdedit`)
- Service management (`sc config`, `net stop`)
- Task scheduler modifications (`schtasks`)
- File permission changes (`icacls`)

## 🔍 Detection

Most antivirus solutions will flag this script as malicious due to its behavior patterns. This is expected and confirms the script's effectiveness at demonstrating security bypass techniques.

---

**REMEMBER: With great power comes great responsibility. Use this knowledge ethically and legally.**

```
dBBBBb  dBBBP dBBBBP dBBBBBBP dBBBBP dBBBBBb  
   dBP dBP.BP dBP.BP      dBP dBP        BB    
  dBP dBP.BP dBP.BP     dBP  dBP    dBP  BB    
 dBP dBP.BP dBP.BP     dBP   dBP    dBP  BB    
dBP dBBBBP dBBBBP     dBP    dBBBBP dBBBBBBB   
```
