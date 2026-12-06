# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.serveraddr 127.0.0.1 \
  --rfsimulator.prop_delay 20 \
  --rfsimulator.options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

Record the values from your log:

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
2. Which line proves that the UE successfully found and synchronized with the cell?

![t1-leo-sync](screenshots/lab6/t1-leo-sync.png)

Lines 68/73 show that both channel models (`rfsimu_channel_enB0` for downlink and `rfsimu_channel_ue0` for uplink) loaded the `SAT_LEO_TRANS` model with a 600 km orbit. Line 76 shows the configured RFsimulator propagation delay (20 ms, 153600 samples). Line 84 is the first `Downlink delay` / `Doppler shift SAT->UE` line, and line 99 is `Initial sync successful, PCI: 0`.

1. **`propagation delay` (line 76)** is the static value passed with `--rfsimulator.prop_delay 20`. RFsimulator uses it to size its sample buffer (20 ms = 153600 samples at 7.68 Msps), so it is a fixed configuration value and an upper bound. The **first `Downlink delay` (line 84, 18.885 ms)** is computed by the `SAT_LEO_TRANS` channel model from the real geometry at that moment. Line 83 places the satellite at (0, -2830.8 km, 6377.9 km) and the UE is at (0, 0, 6377.9 km), so the slant range is about 2830.8 km, or 9.44 ms one way. The payload is transparent, so the signal goes gNB → satellite → UE: 2 × 9.44 ms ≈ 18.885 ms. The two values differ because one is a fixed configuration and the other follows the satellite's position. The satellite also keeps moving, so the downlink delay changes over time (18.885 → 18.839 → 18.793 → 18.747 ms in lines 84, 88, 136, 141, about -46 µs per second). The Doppler shift (57.34 kHz on a 2488.4 MHz carrier) corresponds to a radial speed of about 6.9 km/s, which matches the satellite velocity in the log. The UE also measured `Carrier Frequency offset 57340 Hz` at line 98.
2. Line 99, **`[PHY] Initial sync successful, PCI: 0`**, proves it. The lines before it show the steps: `pbch decoded sucessfully, ssb index 0`, `Cell Detected with GSCN: 0`, `In synch, rx_offset 52524 samples`, and `Measured Carrier Frequency offset 57340 Hz`. So the UE found the PSS/SSS, decoded the PBCH, and locked onto the cell's timing and frequency, even with an 18.9 ms delay and a 57 kHz Doppler shift.

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 1
MIB transport channel = BCH
SIB1 frame number = 2
SIB1 transport channel = DL-SCH (SI-RNTI 0x0000)
SIB1 trackingAreaCode = 0x00a000 (40960)
```

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?

MIB (frame 1):

![t2-mib](screenshots/lab6/t2-mib.png)

SIB1 (frame 2):

![t2-sib1](screenshots/lab6/t2-sib1.png)

Frame 1 is a `MAC-NR BCCH PDU (3 bytes, on BCH transport)` containing `BCCH-BCH-Message → mib` (`subCarrierSpacingCommon: scs15or60`, `pdcch-ConfigSIB1` with CORESET0 = 2 / SearchSpace0 = 2, `cellBarred: notBarred`). Frame 2 is a `MAC-NR BCCH PDU (107 bytes, on DL-SCH transport)` sent with SI-RNTI. It contains `BCCH-DL-SCH-Message → systemInformationBlockType1` with PLMN 208/95, `trackingAreaCode` 40960 (the value passed with `--gNBs.[0].tracking_area_code 40960`) and `cellIdentity` 12345678.

1. MIB and SIB1 are **broadcast** information, not messages sent to one UE. The gNB does not know when a UE will arrive or which UEs are listening, so it repeats them on a fixed schedule. The MIB goes on the PBCH with every SSB burst (80 ms TTI, repeated inside it) and SIB1 on its own period (160 ms with repetitions). A UE that powers on, loses sync, or reselects to the cell can then read them at any time without asking. In my capture 3298 of the 3984 frames match the MIB/SIB1 filter.
2. NTN does not replace the normal NR access procedure. It adds to it. The UE still needs the **MIB** to get the SFN, subcarrier spacing and the location of CORESET0/SearchSpace0, because without it the UE cannot find the PDCCH that schedules SIB1. It still needs **SIB1** for the PLMN/TAC/cell identity (cell selection), `servingCellConfigCommon` (band 254, BWP, TDD pattern, **RACH configuration**), and `si-SchedulingInfo`. SIB1 also says how other SIs are scheduled, and SIB19 itself is found through SI scheduling. The UE cannot read SIB19 or send a PRACH without SIB1. In the UE log, `SIB1 decoded` (line 104) comes before `Found SIB19` (line 111) and before the first PRACH (line 117).

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = DL-SCH (SI-RNTI 0x0000)
ntn-UlSyncValidityDuration-r17 = s5 (5 s)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
2. Why does an NTN UE need timing/drift and satellite position/velocity information?
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?

SIB19 in Wireshark (frame 18, the first SIB19 in the capture):

![t2-sib19](screenshots/lab6/t2-sib19.png)

UE log:

![t2-sib19-log](screenshots/lab6/t2-sib19-log.png)

`Found SIB19` is at line 111. In OAI v2.4.0 the string `timing_advance_ntn:` is not printed, so the second command returns nothing. The NTN compensation the UE calculated from SIB19 is printed on line 114, three lines later, and the third command shows it: `k_offset = 40 ms (40 slots), total_ta_ms = 37.645992 ms, total_ta_drift = -92.171438 µs/s, ..., computed timing_advance = 289089 samples`. Line 113 also shows `val430:5 s, T430:5000 ms`, which is the validity duration from SIB19.

1. MIB and SIB1 describe the **cell**: how to find it, how to read it, and how to access it. SIB19 describes the **satellite that relays the cell**. It contains timing information for the feeder link (`ta-Common-r17` / `ta-CommonDrift-r17`), the scheduling offset (`cellSpecificKoffset-r17`), how long this information stays valid (`ntn-UlSyncValidityDuration-r17`), and the satellite **ephemeris** (`positionVelocity-r17`: X/Y/Z position and VX/VY/VZ velocity). None of this exists in a terrestrial cell.
2. The round trip in this setup is about 37.6 ms, much longer than the cyclic prefix or the normal TA range. If the UE sent its PRACH using only the downlink timing, the preamble would reach the gNB tens of ms late and miss the PRACH occasion. The UE therefore computes its own TA before Msg1: TA = `ta-Common` (feeder link) + 2 × (UE-to-satellite distance) / c (service link). It gets the service-link part from the satellite's **position** in SIB19 and its own position (`position0` in `ue.conf`). The satellite moves at about 7.5 km/s, so this TA changes all the time. The **drift** values (`ta-CommonDrift`, plus the **velocity** in the ephemeris) let the UE keep the TA and its Doppler pre-compensation up to date between SIB19 updates, within the 5 s `ntn-UlSyncValidityDuration`. The decoded values match the log. `ta-Common` 4627000 × 4.072 ns = 18.84 ms, and the service-link round trip is about 18.8 ms, which together give `total_ta_ms = 37.65 ms`. `ta-CommonDrift` -230000 × 0.2 ns/s = -46 µs/s, and adding the service-link drift gives `total_ta_drift = -92.17 µs/s`. The ephemeris `positionY` -2166908 × 1.3 m = -2816.98 km, `positionZ` 4910784 × 1.3 m = 6384.02 km, `velocityVY` 115246 × 0.06 m/s = 6914.8 m/s, and `velocityVZ` 50853 × 0.06 m/s = 3051.2 m/s. These are the same position and velocity that the channel model prints at UE log line 135 (`Position = (0, -2816980, 6384019), Velocity = (0, 6914.74, 3051.16)`).
3. **Yes.** Wireshark shows `cellSpecificKoffset-r17: 40`, and the UE log shows `k_offset = 40 ms (40 slots)`. With 15 kHz SCS a slot is 1 ms, so 40 slots = 40 ms. This proves that the UE decoded the same SIB19 the gNB broadcast and applied its value to uplink scheduling. K_offset is added to the normal grant timing (K2 for PUSCH, K1 for HARQ feedback, and the RAR-to-Msg3 delay) so that the UE has enough time to send its uplink, already advanced by the large TA, by the slot the gNB expects. The effect is visible in Task 3 / Task 5, where Msg3 is scheduled 48 slots after the RAR.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 1
Successful-chain PRACH frame.slot = 758.4
Successful-chain preambleIndex = 63
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 835
RAPID = 63
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?

UE log:

![t3-prach-log](screenshots/lab6/t3-prach-log.png)

Wireshark (frame 835):

![t3-rach-preamble](screenshots/lab6/t3-rach-preamble.png)

Line 116 is the MAC scheduler choosing the RACH occasion (frame 758, slot 4, symbol 10). Line 117 is the only actual transmission: `PRACH [UE 0] in frame.slot 758.4 ... preambleIndex = 63`. In this run the first attempt succeeded, so there is only one PRACH. The second command shows the rest of the chain in the UE log: `RAR-Msg2 decoded` (118), `RA-RNTI 0043` (119), `Found RAR with the intended RAPID 63` at 759.1 (121), and `RA-Msg3 transmitted` at 763.9 (123). Wireshark frame 835 is `RACH Preamble chosen for UE 0 (RAPID=63, attempt=0)` at SFN 758 / subframe 4. On the gNB side, `Lab6-NTN-gnb.log` line 170 shows `758.4 Initiating RA procedure with preamble 63 ... delay 0`.

1. **preambleIndex 63** (UE log line 117) matches **RAPID 63** in tracer frame 835. The frame/slot also matches (758.4 in both). This shows that the preamble the UE sent at 758.4 is the one the gNB detected, so the UE log and the gNB trace describe the same Random Access attempt. The gNB reports `delay 0` for this preamble, meaning the UE's TA pre-compensation from SIB19 (about 37.6 ms) worked: the preamble arrived aligned with the gNB's PRACH occasion even though the real round trip is about 37.6 ms.
2. **No.** The tracer runs inside the gNB, so it only records preambles the gNB **detected**. A preamble can be transmitted and still not be logged if it arrives with too much timing error, falls outside the PRACH window, or is below the detection threshold. The UE log records what the UE *transmitted*. The tracer records what the gNB *received*. A missing RAPID means the gNB did not detect that preamble, not that the UE never sent it. I actually saw this in a second run with the lab command, where the UE sent 11 PRACHs before succeeding. The UE log is the evidence that a PRACH was sent. The tracer and the RAR show which one was received.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 836
RA-RNTI = 67 (0x0043)
RAPID = 63
Timing Advance = 0
Temporary C-RNTI = 64094 (0xfa5e)
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?

![t3-rar](screenshots/lab6/t3-rar.png)

Frame 836 is `MAC-NR RAR (RA-RNTI=67) (BI=0) (RAPID=63 TA=0 Temp C-RNTI=64094)`, sent at SFN 759, slot 1. It contains a Backoff Indicator subPDU (5 ms) and one RAPID subPDU with `Timing Advance: 0`, the Msg3 UL grant (frequency allocation 175, MCS 1, TPC 0 dB), and `Temporary C-RNTI: 0xfa5e (64094)`. The UE log uses the same RA-RNTI (`[RA-RNTI 0043]`, line 119) and finds it at 759.1 (line 121). The gNB log line 172 shows the TC-RNTI `fa5e`.

1. **Yes.** The RAR `RAPID` is 63, the same as the successful-chain `preambleIndex` 63 from Step 1 (and the tracer RAPID in frame 835). The UE accepts a RAR only if it contains its own RAPID (`Found RAR with the intended RAPID 63`). The match shows that this RAR answers the UE's preamble, so the UE takes the TA, the Msg3 grant and the Temporary C-RNTI from it. **Timing Advance = 0** is expected in NTN: the UE had already applied the full 37.6 ms TA it computed from SIB19, so the gNB measured no residual timing error (`delay 0`) and had nothing to correct.
2. The **Temporary C-RNTI** (0xfa5e) is the identity the gNB uses for the UE while contention is not yet resolved. The UE scrambles Msg3 (PUSCH) with it, and the gNB uses it to schedule Msg4 on the PDCCH. If contention resolution succeeds, it becomes the UE's C-RNTI. The same RNTI must appear again as the `Context RNTI` of **Msg3 `RRCSetupRequest`** (frame 843), **Msg4 `RRCSetup`** (frame 844), and **`RRCSetupComplete`** (frame 865). All three show RNTI 64094 (Task 4).

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 843
Context RNTI = 64094 (0xfa5e)
ue-Identity type = randomValue (0xc3c2205c96, 39 bits)
establishmentCause = mo-Signalling
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?

![t4-rrcsetuprequest](screenshots/lab6/t4-rrcsetuprequest.png)

Frame 843 is a `MAC-NR UL-SCH` PDU (uplink, SFN 763 slot 9, the slot granted in the RAR). It carries LCID 52 (CCCH, 48 bits) with `UL-CCCH-Message → rrcSetupRequest` (`ue-Identity: randomValue`, `establishmentCause: mo-Signalling`) followed by padding. The gNB log line 175 shows `Received SDU for CCCH length 6 for UE fa5e`.

1. **Yes.** The Context RNTI is 64094 (0xfa5e), the same as the RAR's Temporary C-RNTI. This shows that the UE used the grant and temporary identity from Msg2 to send Msg3, so frames 835 (Msg1), 836 (Msg2) and 843 (Msg3) belong to the same Random Access procedure. Msg3 was sent at 763.9, 48 slots after the RAR at 759.1. This is longer than in Lab 5 because the 40-slot K_offset from SIB19 is added.
2. **No.** `RRCSetupRequest` is only the UE asking for a connection. Contention is not resolved yet: another UE could have chosen the same preamble and sent its own Msg3 on the same grant. The gNB has not answered with `RRCSetup` and the Contention Resolution identity (Msg4), and the UE has not applied the configuration or sent `RRCSetupComplete`. The UE is still in RRC_IDLE. Run 1 shows why the remaining steps matter: the gNB received Msg3 but never received the UE's Msg4 ACK or RRCSetupComplete, so the gNB considered the RA procedure failed.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number = 844
Context RNTI = 64094 (0xfa5e)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes (UE Contention Resolution Identity 1c3c2205c966)
SRB identity = 1
```

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?

![t4-rrcsetup](screenshots/lab6/t4-rrcsetup.png)

Frame 844 is `MAC-NR DL-SCH (Contention Resolution) (LCID:0 166 bytes)` to RNTI 0xfa5e (SFN 764 slot 8). It holds two MAC subPDUs: the **UE Contention Resolution Identity** MAC CE (LCID 62, `1c3c2205c966`) and a CCCH SDU with `DL-CCCH-Message → rrcSetup`, containing `rrc-TransactionIdentifier: 1`, `radioBearerConfig → srb-ToAddModList → srb-Identity: 1`, and `masterCellGroup` (`CellGroupConfig`: RLC-AM bearer for SRB1 on LCID 1, MAC config with SR/BSR/TAG, physical-cell-group and spCellConfig). The gNB log shows `Send RRC Setup` (line 182) and `Generate Msg4` (line 183).

1. It is sent **from the gNB to the UE** (downlink DL-SCH, DL-CCCH on SRB0). It is **Msg4**, the last message of the 4-step contention-based Random Access, and also the RRC response to the UE's `RRCSetupRequest`. The procedure is Msg1 PRACH (UE→gNB) → Msg2 RAR (gNB→UE) → Msg3 RRCSetupRequest (UE→gNB) → **Msg4 RRCSetup + Contention Resolution (gNB→UE)**.
2. The gNB is doing two things in one PDU:
   - **Finishing Random Access / contention resolution.** The Contention Resolution Identity `1c 3c 22 05 c9 66` is a copy of the first 48 bits of the UE's Msg3 CCCH SDU (the same `RRCSetupRequest` bytes, `…c3c2205c96…`, as in frame 843). The UE compares it with what it sent, sees a match, and knows it won contention. Its Temporary C-RNTI 0xfa5e becomes its C-RNTI (UE log line 124: `4-Step RA procedure succeeded. CBRA: Contention Resolution is successful.`). Any other UE that sent a different Msg3 would see a mismatch and restart RA.
   - **Configuring the RRC connection.** `radioBearerConfig` creates **SRB1** (the first dedicated signalling bearer, which `RRCSetupComplete` will use). `masterCellGroup` gives the UE its dedicated lower-layer setup: an RLC-AM entity and logical channel for SRB1, MAC parameters (SR, BSR, timing advance group, PHR), and the dedicated PDCCH/PUCCH/PUSCH config of the SpCell. After applying it (`Applying CellGroupConfig from gNodeB`, UE log line 129) the UE can send and receive on DCCH.

   The gNB log shows this Msg4 was ACKed on the first transmission at 769.4 (`Received Ack of Msg4. CBRA procedure succeeded (UE Connected)`, line 186).

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = 865
Context RNTI = 64094 (0xfa5e)
rrc-TransactionIdentifier = 1
selectedPLMN-Identity = 1
```

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

Top of the packet (UL-SCH, Context RNTI, RLC-NR and start of the PDCP SRB1 context):

![t4-rrcsetupcomplete](screenshots/lab6/t4-rrcsetupcomplete.png)

Same packet scrolled down (PDCP uplink / SRB-1 / DCCH context, `rrcSetupComplete`, transaction ID, selected PLMN and NAS Registration request):

![t4-rrcsetupcomplete-b](screenshots/lab6/t4-rrcsetupcomplete-b.png)

Frame 865 is `MAC-NR UL-SCH (LCID:1 25 bytes) (PHR ...) (Short BSR ...)` from RNTI 0xfa5e at SFN 780 slot 1. The RRC message was segmented by RLC-AM: frame 865 is the last of three segments (frames 857, 860, 865), and Wireshark reassembles the 38-byte SDU there. The context is `RLC-NR UEId=1 [UL] [AM] SRB:1` → `PDCP-NR (SN=0) [Configuration: UEId=1 SRB-1 (direction=Uplink, plane=Signalling)]`, Bearer type DCCH → `UL-DCCH-Message → rrcSetupComplete` with `rrc-TransactionIdentifier: 1`, `selectedPLMN-Identity: 1`, and a `dedicatedNAS-Message` decoded as **5GMM Registration request** (initial registration, plain NAS). The gNB log line 188 shows `Received RRCSetupComplete (RRC_CONNECTED reached)`.

1. **Yes.** The RNTI is 64094 (0xfa5e), the same as the RAR Temporary C-RNTI (frame 836), Msg3 (843) and Msg4 (844). After contention resolution it became the UE's C-RNTI and the UE now uses it for dedicated signalling. `rrc-TransactionIdentifier = 1` matches the identifier in `RRCSetup` (frame 844). The UE copies it back so the gNB can tell which RRC procedure is being completed. Together these prove that the same UE that won contention received the `RRCSetup`, applied it (it is now sending on SRB1 / DCCH with RLC-AM and PDCP, which only exist because of that RRCSetup), and confirmed it.
2. `RRCSetupComplete` completes the **RRC Connection Setup procedure** (and so the whole initial-access chain started by Msg1). It is the first message on SRB1 and moves the connection to RRC_CONNECTED on both sides. **No**, it does not show that 5GC Registration is complete. The `dedicatedNAS-Message` is only a container. Here it carries the *first* NAS message, `Registration request`, which the gNB still has to forward to the AMF in an NGAP Initial UE Message. Registration would still need authentication, NAS security mode, and Registration Accept/Complete, none of which appear in this lab. In this run the gNB log at lines 189-190 shows `Selected PLMN in the NG Initial UE Message` followed by `No AMF is associated to the gNB`, so the Registration request never reached the AMF and registration did not complete, even though the RRC connection did.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 124
Received NR_RRCSetup = line 125
State = NR_RRC_CONNECTED = line 127
Generating RRCSetupComplete = line 130
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?

![t4-rrc-state](screenshots/lab6/t4-rrc-state.png)

gNB-side confirmation of the same procedure (Msg1 → Msg3 → Msg4 ACK → RRCSetupComplete):

![t4-gnb-rrc](screenshots/lab6/t4-gnb-rrc.png)

1. `4-Step RA procedure succeeded` (line 124, at 764.8) is a **MAC** event. It means the UE decoded Msg4 and the Contention Resolution Identity matched its Msg3, so the UE won contention and has a valid C-RNTI. It says nothing about the **RRC** layer: the UE still has to decode and apply the `RRCSetup` (line 125), create SRB1, enter RRC_CONNECTED (127), and send `RRCSetupComplete` (130), and the gNB has to receive it. Run 1 shows the gap. There the UE logged contention resolution success and RRC_CONNECTED, but the gNB never received the Msg4 HARQ ACK or the RRCSetupComplete, and it declared `RA Procedure failed at Msg4!`. So RA success on the UE side alone does not prove RRC Connection Setup is complete.
2. `State = NR_RRC_CONNECTED` proves that the UE's RRC entity accepted the `RRCSetup`, applied the radio bearer and cell group configuration (SRB1 exists, `Added srb 1`), and now has a dedicated RRC connection with this gNB, which it confirms with RRCSetupComplete. In run 3 the gNB also reached the state (`Received RRCSetupComplete (RRC_CONNECTED reached)`). **No**, it does not prove 5GC Registration or PDU Session establishment. Those are NAS procedures between the UE and the AMF/SMF that happen *over* the RRC connection afterwards. Right after RRC_CONNECTED the UE only *generates* a `Registration Request` (line 128), and the gNB then reports no AMF association. There is no Registration Accept, no PDU Session, and no `oaitun_ue1` IP address in this run.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

`UE log Lx` = line in `Lab6-NTN-ue.log`, `gNB log Lx` = line in `Lab6-NTN-gnb.log`, `F#` = Wireshark frame in `Lab6-NTN-macnr.pcap`.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: 1. LEO channel SAT_LEO_TRANS, 600 km orbit (UE log L68/L73)<br/>propagation delay 20 ms (UE log L76)<br/>Downlink delay 18.885 ms, Doppler SAT to UE 57.341 kHz (UE log L84)
    Note over UE: 2. Cell search / initial sync<br/>CFO 57340 Hz (UE log L98)<br/>Initial sync successful, PCI 0 (UE log L99)
    gNB-->>UE: 3a. MIB on BCH (F1)
    gNB-->>UE: 3b. SIB1 on DL-SCH, TAC 40960 (F2), SIB1 decoded (UE log L104)
    gNB-->>UE: 3c. SIB19 ntn-Config-r17 (F18), Found SIB19 (UE log L111)
    Note over UE: k_offset 40 slots, total TA 37.646 ms<br/>pre-compensated before Msg1 (UE log L114)
    UE->>gNB: 4. Msg1 PRACH, preambleIndex 63 @ 758.4 (UE log L117, F835 RAPID 63, gNB log L170)
    gNB-->>UE: 5. Msg2 RAR, RA-RNTI 0x43, RAPID 63, TA 0, TC-RNTI 0xfa5e (F836, UE log L121)
    UE->>gNB: 6. Msg3 RRCSetupRequest @ 763.9, RNTI 0xfa5e (F843, UE log L123)
    gNB-->>UE: 7. Msg4 RRCSetup + Contention Resolution, TxId 1, SRB1 (F844, gNB log L182)
    Note over UE: 4-Step RA succeeded (UE log L124)<br/>Received NR_RRCSetup (UE log L125)
    UE->>gNB: Msg4 HARQ ACK (gNB log L186)
    Note over UE: 9. State = NR_RRC_CONNECTED (UE log L127)
    UE->>gNB: 8. RRCSetupComplete, TxId 1, + NAS Registration request (UE log L130, F865)
    Note over gNB: Received RRCSetupComplete, RRC_CONNECTED reached (gNB log L188)
```

Solid arrows are uplink (UE → gNB) and dashed arrows are downlink (gNB → UE), as in the Lab 5 chart. In OAI the UE logs `State = NR_RRC_CONNECTED` (L127) when it applies RRCSetup, just before it generates RRCSetupComplete (L130). The connection is confirmed on both sides only when the gNB receives RRCSetupComplete (gNB log L188).

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | Cell search → MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup + Contention Resolution → RRCSetupComplete | Same messages in the same order and direction (plus an extra SIB19 broadcast before Msg1) | **Same** (the RA/RRC sequence itself) | F1 MIB, F2 SIB1, F835 PRACH, F836 RAR, F843 RRCSetupRequest, F844 RRCSetup, F865 RRCSetupComplete; UE log L117 → L121 → L123 → L124/L125 → L130 |
| System information the UE must read | MIB + SIB1 | MIB + SIB1 **+ SIB19** (`ntn-Config-r17`: K_offset, ta-Common/drift, ephemeris, validity) before Msg1 | **Different** | F18 SIB19; UE log L104 `SIB1 decoded`, L111 `Found SIB19`, L113 `T430:5000 ms`, L114 `k_offset = 40 ms`, first PRACH only at L117 |
| Timing relationship between Msg2 and Msg3 | RAR decoded at 554.10, Msg3 sent at 554.19: 9 slots × 0.5 ms (30 kHz SCS) ≈ 4.5 ms | RAR at 759.1, Msg3 at 763.9: 48 slots × 1 ms (15 kHz SCS) = 48 ms, of which 40 slots are the SIB19 `cellSpecificKoffset` | **Different** (K_offset added) | UE log L121 `[759.1] Found RAR`, L123 `[763.9] RA-Msg3 transmitted`; gNB log L172 `Msg3 scheduled at 763.9 (759.1 TDA 0)`; F836 at SFN 759 slot 1, F843 at SFN 763 slot 9; F18 `cellSpecificKoffset-r17: 40` |
| Number of Msg1 transmissions | 1 (preambleIndex 16 at 553.19, RAPID 16) | 1 (preambleIndex 63 at 758.4, RAPID 63, attempt 0) | **Same** in this run (in NTN more retries are possible: my 2nd run with the lab command needed 11) | UE log L117 (only `PRACH [UE 0]` line); F835 `RACH Attempt Number: 0`; gNB log L170 |
| Source of the timing advance | Closed loop from the gNB: measured on the PRACH and sent in the RAR (TA = 0 because rfsim has no delay); no UE pre-compensation | **Open loop at the UE first**: UE computes TA = ta-Common + service-link round trip from SIB19 ephemeris ≈ 37.646 ms (289089 samples) **before** Msg1, and keeps updating it from the drift (`--autonomous-ta`). The RAR TA only corrects the residual, which is 0 here | **Different** | UE log L114 `total_ta_ms = 37.645992 ms ... computed timing_advance = 289089 samples`; F18 `ta-Common-r17: 4627000`, `ta-CommonDrift-r17: -230000`, `positionVelocity-r17`; gNB log L170 `delay 0`; F836 `Timing Advance: 0` |
| Final RRC state | RRC_CONNECTED (UE log `State = NR_RRC_CONNECTED`, RRCSetupComplete in PCAP) | RRC_CONNECTED on UE and gNB | **Same** | UE log L127 `State = NR_RRC_CONNECTED`, L130 `Generating RRCSetupComplete`; F865 `rrcSetupComplete`; gNB log L188 `Received RRCSetupComplete (RRC_CONNECTED reached)` |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.

1. **Protocol (RRC/MAC procedure) differences:**
   - **System information:** reading SIB19 is a real procedural addition. The UE must acquire a new SIB (and apply its `ntn-Config`) before it is allowed to start Random Access, and it has to re-read it before the 5 s `ntn-UlSyncValidityDuration` (T430) expires.
   - **Source of the timing advance:** the UE now computes and applies its own TA from broadcast ephemeris and keeps updating it from the drift, instead of only waiting for a TA from the network. The MAC behaviour (UE-autonomous pre-compensation before Msg1) is new, not just a different number.

   **Parameter / timing / channel differences only:**
   - **Message sequence and names:** identical. NTN reuses the same 4-step RA and RRC Setup messages, so there is no difference here.
   - **Msg2 → Msg3 timing:** the procedure (RAR grant → Msg3 after a scheduled delay) is unchanged. Only the delay value changes, because a K_offset of 40 slots is added and the numerology is different (15 kHz vs 30 kHz).
   - **Number of Msg1 transmissions:** retransmission is the same RA mechanism in both. How many attempts are needed depends on the channel and on how accurate the UE's pre-compensation is (1 in both runs here, 11 in my second NTN run), not on a different procedure.
   - **Final RRC state:** the same RRC_CONNECTED state is reached by the same RRCSetup/RRCSetupComplete exchange. Only the delay to reach it differs.
2. **Yes, the state means the same thing in both labs.** In Lab 5 and in Lab 6, `RRC_CONNECTED` proves that the UE finished Random Access (won contention, got a C-RNTI), received and applied `RRCSetup` (SRB1 and the master cell group exist), and sent `RRCSetupComplete` on SRB1. In this Lab 6 run the gNB also confirms it (`RRC_CONNECTED reached`, gNB log L188). In **neither** lab does it prove NAS Registration, authentication/security, or a PDU session. Those are 5GC procedures carried over the RRC connection afterwards. In Lab 6 the Registration Request was only generated (UE log L128) and the gNB had no AMF association. In NTN, `RRC_CONNECTED` also does not mean the uplink will *stay* synchronized. The UE has to keep tracking the moving satellite (TA drift, Doppler, SIB19 validity). My run 1 showed a UE that logged `NR_RRC_CONNECTED` while the gNB never received its uplink and declared the RA failed. So the state on the UE side alone is weaker evidence in NTN than in the terrestrial lab, and the gNB side (RRCSetupComplete received, Msg4 ACKed) should also be checked.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
