# Debugging Log - 2025 Week 34 (Aug 19-25)

[← Back to Current Log](Debugging-Log) | [Archive Index](Debugging-Archive)

---

## Week 34 Entries

### 2025-08-25-001
**Time:** Unknown  
**Activity:** AWS Gateway Issues Investigation  
**Facts:**
- Observed connection issues with AWS EC2 gateway
- Found online reports of UDP issues with AWS
- Port 31337 identified as potentially problematic (known backdoor port)
- Set up alternative gateway on nova.locut.us (different provider)
**Result:** Similar issues observed on new provider

---

### 2025-08-24-001
**Time:** Unknown  
**Activity:** River Multi-User Testing on Same Peer  
**Facts:**
- Testing configuration used two River users on same peer
- This configuration is not well tested according to team
- May cause issues with WebSocket API
**Result:** Various failures, inconsistent behavior

---

### 2025-08-20-001 (Approximate)
**Time:** Unknown  
**Activity:** Gateway Testing Framework Development  
**Repository:** freenet-testing-tools  
**Facts:**
- Created comprehensive test framework at `~/code/freenet/freenet-testing-tools/gateway-testing/`
- Includes multi-user River tests
- Can target local or remote gateways
- Generates detailed logs and test reports

---

*Note: Entries from this week may have less precise timestamps as they were reconstructed from discussion.*