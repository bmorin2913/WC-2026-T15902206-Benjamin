# Lab 5: From Initial Access to RRC Connection Setup (Student Guide)

## 1. Lab Goal

In Lab 1, you observed UE registration with the 5GC and the establishment of data service. This lab moves the observation point earlier: before registering with the Core network, how does a UE find a gNB, obtain cell system information, perform Random Access, and finally establish an RRC connection?

The main procedure in this lab is:

```text
Cell search / initial synchronization
→ MIB / SIB1
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

This lab ends at `RRC_CONNECTED`. NAS Registration, Authentication, and PDU Session establishment belong to the Core network scope covered in Lab 1.

## 2. Evidence Used in This Lab

You will receive three files produced by the same successful OAI run:

| File | Purpose |
|---|---|
| `Lab5-ue.log` | Observe UE cell search, synchronization, PRACH, and RRC state. |
| `Lab5-gnb.log` | Cross-check gNB-side behavior when needed. |
| `Lab5.pcap` | Use Wireshark to observe MIB, SIB1, RAR, and RRC messages. |

You are not required to start OAI for this lab. Your main task is to reconstruct and explain the access procedure using the supplied log and PCAP files. Section 7 provides optional steps for reproducing the files yourself.

## 3. Learning Objectives

After completing this lab, you should be able to:

1. Explain the UE procedure from Cell Search to `RRC_CONNECTED` in the correct order.
2. Distinguish the roles of broadcast system information, Random Access, and RRC Connection Setup.
3. Obtain complementary evidence from a UE log and a Wireshark MAC-NR trace.
4. Explain the meaning of `RRC_CONNECTED` and how it differs from 5GC Registration.

## 4. Open the Supplied Files

Perform all analysis from the `openairinterface5g` repository root. Put the three supplied files in `lab5-artifacts/`, or in another location of your choice. If you use another location, adjust the paths in the commands accordingly.

```text
lab5-artifacts/Lab5-ue.log
lab5-artifacts/Lab5-gnb.log
lab5-artifacts/Lab5.pcap
```

Open `lab5-artifacts/Lab5.pcap` in Wireshark.

If Wireshark shows only UDP packets or the `nr-rrc` filter does not work, complete the following setup once:

1. Open **Analyze → Enabled Protocols...**, search for, and enable `MAC-NR-FRAMED`.
2. Open **Preferences → Protocols → MAC-NR** and enable NR RRC decoding for BCCH/CCCH data.
3. Open **Preferences → Protocols → RLC-NR** and enable RRC decoding for CCCH data and AM reassembly.
4. Close and reopen the PCAP.

## 5. Submission and Grading

Add a brief explanation below every screenshot. You do not need to draw boxes or arrows on screenshots.

### Task 1: From Cell Search to Msg2 RAR — 35 points

Complete the following four steps in order. For each step, provide the requested values or screenshots and briefly explain what the evidence shows and why it matters in the access procedure.

#### Step 1: Find Cell Search and Initial Synchronization — 8 points

Run the following command on `Lab5-ue.log`:

```bash
grep -nE 'Starting cell search|Initial sync successful' lab5-artifacts/Lab5-ue.log
```

Record whether UE synchronization succeeded and the PCI value. 

![t1-sc1](screenshots/lab5/t1-sc1.png)

We can see that the UE synchronization succeeded since line 63 says "Initial sync successful". It also says that the PCI value is 0.

Explain: after completing initial synchronization, what is the UE able to do?

After the synchronization is complete, the UE is not actually connected to anything yet. However, it knows the downlink frame, slot timing and frequency offset, which allows it to line up with the gNB's radio frames. It also knows the cell's identity with the PCI value, which allows it to read it's reference signals. Finally, it can decode the PBCH, which carries the MIB. The MIB can then tell the UE where to find SIB1.

#### Step 2: Find MIB and SIB1 — 8 points

In Wireshark, enter:

```text
nr-rrc
```

Find one `MIB` packet and one `SIB1` packet. Record the frame number of each and provide screenshots.

MIB (frame number = 2):
![t1-mib](screenshots/lab5/t1-mib.png)

SIB1 (frame number = 1):
![t1-sib1](screenshots/lab5/t1-sib1.png)

MIB and SIB1 are repeatedly broadcast system-information messages. The UE must obtain the common configuration before it can continue the access procedure. Briefly explain the purpose of MIB and SIB1 for UE access.

The MIB is a `BCCH-BCH-Message` carried on the BCH, which is the PBCH inside the SSB that the UE already decoded during cell search. It carries the minimum information needed to keep reading the cell: `systemFrameNumber`, `subCarrierSpacingCommon`, `ssb-SubcarrierOffset`, `dmrs-TypeA-Position`, and `pdcch-ConfigSIB1`, which tells the UE where the PDCCH (CORESET#0 / search space 0) that schedules SIB1 is located. It also carries the `cellBarred` flag. Without the MIB, the UE would not know where to find SIB1.

SIB1 is a `BCCH-DL-SCH-Message` (`systemInformationBlockType1`) sent on the PDSCH and scheduled with SI-RNTI. It contains `cellSelectionInfo`, `cellAccessRelatedInfo` (PLMN, tracking area, cell identity), `servingCellConfigCommon` (common DL/UL and TDD configuration, including the PRACH/RACH configuration) and `ue-TimersAndConstants`. This is the common cell configuration the UE needs before it can start Random Access, since it defines how and where the UE may send Msg1.

The MIB tells the UE how to find SIB1, and SIB1 provides the cell access information and RACH configuration needed to start Random Access. Both are broadcast repeatedly so that any UE can read them before it has an RRC connection.


#### Step 3: Find Msg1 PRACH — 8 points

Run the following command on the UE log:

```bash
grep -nE 'PRACH' lab5-artifacts/Lab5-ue.log
```

![t1-sc2](screenshots/lab5/t1-sc2.png)

Record the Msg1 log line number. From the line that shows the actual PRACH transmission, find:

```text
frame.slot = 553.19
preambleIndex = 16
```

The Msg1 log line is line 81, which is the one that shows the PRACH transmission. The frame.slot is 553.19 and the preambleIndex is 16.

Next, return to Wireshark. Clear the display filter, press `Cmd/Ctrl + F`, choose **Packet details** as the search scope, and search for:

```text
RACH Preamble chosen
```

![t1-rach-preamble](screenshots/lab5/t1-rach-preamble.png)

After locating the PRACH event recorded by the gNB tracer, record:

```text
RAPID = 16
```

This packet is displayed as `MAC-LTE RACH Preamble chosen`; it is the OAI tracer MAC-event format.

Submit one UE-log screenshot and one Wireshark screenshot. Briefly answer:

1. Which Random Access message is this PRACH transmission?

This PRACH transmission is Msg1, the first message of the four-step Random Access procedure. The UE sends a Random Access preamble to the gNB on the PRACH to request access to the cell.

2. At which `frame.slot` and with which `preambleIndex` does the UE log show transmission?

The UE log (line 81) shows the PRACH transmitted at **frame.slot 553.19** with **preambleIndex = 16**.

3. Does the Wireshark `RAPID` match the UE-log `preambleIndex`? What does this show?

Yes, they match. The Wireshark packet (frame 489, `MAC-LTE RACH Preamble chosen for UE 0 (RAPID=16, attempt=0)`) shows RAPID = 16, the same as the UE-log preambleIndex of 16. This shows that the preamble the UE sent is the same one the gNB detected, so the UE log and the gNB trace describe the same Random Access attempt. The gNB's RAR in the next packet (frame 490, `RAPID=16`) also uses this value, which is how the UE knows the response is meant for it.

#### Step 4: Find Msg2 RAR in Wireshark — 11 points

Return to Wireshark and clear the display filter. Press `Cmd/Ctrl + F`, choose **Packet details** as the search scope, and search for `RAR` or `Random Access Response`. After locating the packet, record its frame number and find the following values in `MAC-NR RAR`:

![t1-RAR](screenshots/lab5/t1-RAR.png)

```text
RAPID = 16
Temporary C-RNTI = 61982
```

The Frame number is 490, RAPID = 16 and the Temporary C-RNTI = 61982 (0xF21E).


### Task 2: Complete Random Access and RRC Connection Setup — 40 points

Complete the following steps in order. For each message, provide a screenshot and record the requested frame number, fields, and brief explanation.

#### Step 1: Find RRCSetupRequest — 10 points

In Wireshark, use:

```text
nr-rrc.rrcSetupRequest_element
```

Expand `UL-CCCH-Message → rrcSetupRequest` and find:

```text
Frame number = 491
Context RNTI = 61982
```

![t2-rrcsetup](screenshots/lab5/t2-rrcsetup.png)

Briefly answer:

1. Does the `Context RNTI` match the `Temporary C-RNTI` in the Task 1 / Step 4 RAR? What does this show?
2. Can you claim that the RRC connection has been established after seeing only `RRCSetupRequest`? Why or why not?

```text
Frame number = 491
Context RNTI = 61982
```

Frame 491 is Msg3, sent on the uplink (`MAC-NR UL-SCH`, LCID 52, i.e. CCCH) using the grant the UE received in the RAR. The `UL-CCCH-Message` contains `rrcSetupRequest` with `ue-Identity: randomValue` (0xc8e65ea60e) and `establishmentCause: mo-Signalling`.

1. **Yes, they match.** The `Context RNTI` is 61982, the same as the `Temporary C-RNTI` assigned in the RAR (frame 490). This shows that the UE used the uplink grant and temporary identity from Msg2 to send Msg3, so frames 489 (Msg1), 490 (Msg2) and 491 (Msg3) all belong to the same Random Access procedure.
2. **No.** `RRCSetupRequest` is only the UE's request for a connection. At this point contention has not been resolved: another UE could have picked the same preamble and sent its own Msg3 on the same grant. The gNB has not yet answered with `RRCSetup` (Msg4) carrying the Contention Resolution identity, and the UE has not yet applied the configuration and sent `RRCSetupComplete`. The UE is still in `RRC_IDLE`, so the connection is not established yet.

#### Step 2: Find RRCSetup — 10 points

Clear the previous filter and enter:

```text
nr-rrc.rrcSetup_element
```

Expand `DL-CCCH-Message → rrcSetup` and find:

```text
Frame number = 492
Context RNTI = 61982
rrc-TransactionIdentifier = 1
```

Check whether `Contention Resolution` also appears in the packet.

Below the screenshot, briefly answer:

1. Which message is this in four-step Random Access?
2. What does it mean that `Contention Resolution` and `RRCSetup` appear in the same downlink message?

![t2-rrc2](screenshots/lab5/t2-rrc2.png)

```text
Frame number = 492
Context RNTI = 61982
rrc-TransactionIdentifier = 1
```

`Contention Resolution` does appear in the packet. The MAC header reads `MAC-NR DL-SCH (Contention Resolution) (LCID:0 139 bytes)` and contains a `Subheader: (Contention Resolution)`. The `DL-CCCH-Message → rrcSetup` carries `radioBearerConfig` (SRB1) and `masterCellGroup` (RLC, MAC and physical-layer configuration for the UE).

1. This is Msg4, the final message of four-step Random Access. The gNB sends it on the downlink to the same Temporary C-RNTI (61982) used in Msg2 and Msg3.
2. The single downlink MAC PDU does two jobs at once:
   - It finishes Random Access. The UE Contention Resolution Identity MAC CE echoes the start of the UE's Msg3 (`1c 8e 65 ea 60 e6`, the same bytes the UE sent in its `RRCSetupRequest` in frame 491). The UE compares it with what it sent, confirms that it won contention, and promotes its Temporary C-RNTI 61982 to its C-RNTI. A UE that sent a different Msg3 would see a mismatch and restart Random Access.
   - It starts the RRC connection. The `RRCSetup` gives the UE the SRB1 and cell-group configuration it needs to set up a dedicated signalling connection.

   Sending them together lets the UE resolve contention and receive its RRC configuration in one step, without an extra round trip.

#### Step 3: Find RRCSetupComplete — 12 points

Clear the previous filter and enter:

```text
nr-rrc.rrcSetupComplete_element
```

Select the packet and first verify that `MAC-NR UL-SCH` appears at the top. Expand:

```text
RLC-NR → PDCP-NR → NR Radio Resource Control (RRC) protocol
  → UL-DCCH-Message → message: c1
```

Expand `message: c1` further and confirm that it contains `rrcSetupComplete`. Record:

```text
Frame number = 498
Context RNTI = 61982
rrc-TransactionIdentifier = 1
```

Below the screenshot, briefly answer:

1. Does the `Context RNTI` still match the `Temporary C-RNTI` in the RAR?
2. Does the `rrc-TransactionIdentifier` match the `RRCSetup` in Step 2? What is the purpose of this comparison?

![t2-rrc3](screenshots/lab5/t2-rrc3.png)

```text
Frame number = 498
Context RNTI = 61982
rrc-TransactionIdentifier = 1
```

`MAC-NR UL-SCH` appears at the top of frame 498 (LCID 1). Below it are `RLC-NR` (AM, SRB1), `PDCP-NR` (SRB-1, uplink, signalling plane) and `NR RRC → UL-DCCH-Message → message: c1 → rrcSetupComplete`. Unlike `RRCSetupRequest`, which was sent on CCCH (SRB0) with no RLC/PDCP header, this message travels on **SRB1**, the signalling bearer that `RRCSetup` just configured. It also carries `selectedPLMN-Identity: 1` and a `dedicatedNAS-Message` containing the 5GS NAS Registration request, which starts the Core-network procedures from Lab 1.

1. Yes. The `Context RNTI` is still 61982, the same as the Temporary C-RNTI in the RAR (frame 490), Msg3 (frame 491) and Msg4 (frame 492). After contention resolution in Msg4, that temporary value became the UE's C-RNTI, so the same UE is using it for dedicated signalling.
2. Yes. The `rrc-TransactionIdentifier` is 1, the same as in `RRCSetup` (frame 492). The gNB uses the transaction identifier to match a UE response to the request it belongs to. Seeing the same value confirms that this `RRCSetupComplete` answers that specific `RRCSetup`. The UE applied that configuration and confirms that the RRC connection setup is complete.

#### Step 4: Confirm the Final Random Access and RRC Connection Result — 8 points

Run the following command on the UE log:

```bash
grep -nE '4-Step RA procedure succeeded|Received NR_RRCSetup|RRCSetupComplete|State = NR_RRC_CONNECTED' \
  lab5-artifacts/Lab5-ue.log
```

From the output, record:

```text
4-Step RA procedure succeeded: line 87
Received NR_RRCSetup: line 88
State = NR_RRC_CONNECTED: line 90
Generating RRCSetupComplete: line 93
```

Submit a screenshot of this log output and briefly answer:

1. In log order, what are the three events from successful Random Access to generating `RRCSetupComplete`?
2. What do `4-Step RA procedure succeeded` and `State = NR_RRC_CONNECTED` each prove?

![t2-rrc4](screenshots/lab5/t2-rrc4.png)

```text
4-Step RA procedure succeeded: line 87
Received NR_RRCSetup: line 88
State = NR_RRC_CONNECTED: line 90
Generating RRCSetupComplete: line 93
```

The RNTI in these lines is `0xf21e` = 61982, the same Temporary C-RNTI seen in the RAR, Msg3, Msg4 and `RRCSetupComplete` in Wireshark.

1. After Random Access succeeds (line 87), the UE log shows these events in order:
   1. **Received NR_RRCSetup** (line 88): the UE processes the `RRCSetup` carried in Msg4, received on DL-CCCH (SRB0).
   2. **State = NR_RRC_CONNECTED** (line 90): the UE applies the configuration from `RRCSetup` and moves from `RRC_IDLE` to `RRC_CONNECTED`.
   3. **Generating RRCSetupComplete** (line 93): the UE builds `RRCSetupComplete` and sends it on UL-DCCH over SRB1, the bearer that `RRCSetup` just configured.
2. The two log lines prove different things:
   - **`4-Step RA procedure succeeded`** proves that the MAC-layer Random Access procedure (Msg1 to Msg4) is complete. The log adds `CBRA: Contention Resolution is successful`. The UE matched its Contention Resolution Identity in Msg4, so it won contention and keeps 0xf21e as its C-RNTI. This is a MAC-layer result only and does not yet mean an RRC connection exists.
   - **`State = NR_RRC_CONNECTED`** proves that the RRC layer has accepted and applied `RRCSetup`, so the UE now has a dedicated RRC connection (SRB1) with the gNB. This is a radio (RAN) connection only. It does **not** mean the UE is registered with the 5GC. NAS Registration only starts with the Registration request carried inside `RRCSetupComplete` (frame 498).

### Task 3: Draw an Initial Access MSC Diagram — 25 points

Using the log and Wireshark evidence found in Tasks 1 and 2, draw your own Message Sequence Chart (MSC). It must include two vertical lifelines, `UE` and `gNB`, and the following six messages: MIB/SIB1, Msg1, Msg2, Msg3, Msg4, and `RRCSetupComplete`.

Determine and draw the correct order and direction of the messages yourself. Add a one-sentence purpose next to each arrow.

| Item | Points |
|---|---:|
| UE and gNB lifelines, with the two UE states identified | 5 |
| Complete message order: MIB/SIB1, Msg1, Msg2, Msg3, Msg4, RRCSetupComplete | 12 |
| Correct direction for every message arrow | 5 |
| Reasonable brief purpose for every major stage | 3 |
| **Task 3 subtotal** | **25** |

```mermaid
sequenceDiagram
    participant UE
    participant gNB

    Note over UE: RRC_IDLE
    Note over UE: Cell search and initial sync (UE log line 63, PCI 0)

    gNB->>UE: MIB / SIB1 (BCCH broadcast, frames 2 and 1)
    Note right of UE: Gives the UE the cell timing, where to find SIB1, cell access info, and the RACH configuration.

    UE->>gNB: Msg1: PRACH preamble (preambleIndex 16, frame.slot 553.19, frame 489)
    Note right of UE: Asks the gNB for access and lets it measure the UE's uplink timing.

    gNB->>UE: Msg2: Random Access Response (RAPID 16, Temp C-RNTI 61982, frame 490)
    Note right of UE: Answers the preamble with a timing advance, a Temporary C-RNTI, and an uplink grant.

    UE->>gNB: Msg3: RRCSetupRequest (UL-CCCH / SRB0, RNTI 61982, frame 491)
    Note right of UE: Requests an RRC connection and sends the UE identity used for contention resolution.

    gNB->>UE: Msg4: Contention Resolution + RRCSetup (DL-CCCH, transaction ID 1, frame 492)
    Note right of UE: Resolves contention, so the Temp C-RNTI becomes the C-RNTI, and sends the SRB1 and cell-group configuration.

    Note over UE: RRC_CONNECTED (UE log line 90)

    UE->>gNB: RRCSetupComplete (UL-DCCH / SRB1, transaction ID 1, frame 498)
    Note right of UE: Confirms that RRC setup is complete and carries the NAS Registration request to the 5GC.
```

| Item | Points |
|---|---:|
| Task 1: Initial Access evidence timeline | 35 |
| Task 2: Key-message analysis | 40 |
| Task 3: Initial Access MSC diagram | 25 |
| **Total** | **100** |

## 7. Optional: Reproduce the Log and PCAP Files

This section is not required for the assignment. If you want to generate the same kind of evidence using your own OAI run, follow these steps in an OAI/5GC environment that was already set up in an earlier class.

The commands below assume that you are currently in the `openairinterface5g` repository root. Use three terminals and first create a directory for the artifacts:

```bash
mkdir -p lab5-artifacts
```

### Terminal A: Start the gNB and Wait for the Tracer

```bash
cd cmake_targets/ran_build/build

sudo -E env RFSIMULATOR=server ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim --T_stdout 2 \
  2>&1 | tee ../../../lab5-artifacts/Lab5-gnb.log
```

### Terminal B: Record the gNB MAC/RRC Trace

```bash
cd cmake_targets/ran_build/build

./common/utils/T/tracer/record \
  -d ../../../common/utils/T/T_messages.txt \
  -o ../../../lab5-artifacts/Lab5-gnb-wireshark.raw \
  -on WIRESHARK
```

The gNB in Terminal A continues after the tracer connects.

### Terminal C: Start the UE and Save the UE Log

```bash
cd cmake_targets/ran_build/build

sudo -E RFSIMULATOR=127.0.0.1 ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C 3619200000 \
  2>&1 | tee ../../../lab5-artifacts/Lab5-ue.log
```

After `State = NR_RRC_CONNECTED` appears, wait a few seconds, then stop the terminals in this order: recorder in Terminal B, UE in Terminal C, and gNB in Terminal A.

### Convert the Trace to a Wireshark PCAP

```bash
cd cmake_targets/ran_build/build

./common/utils/T/tracer/macpdu2wireshark \
  -d ../../../common/utils/T/T_messages.txt \
  -i ../../../lab5-artifacts/Lab5-gnb-wireshark.raw \
  -to-file ../../../lab5-artifacts/Lab5.pcap
```

You should obtain:

```text
lab5-artifacts/Lab5-ue.log
lab5-artifacts/Lab5-gnb.log
lab5-artifacts/Lab5.pcap
```
