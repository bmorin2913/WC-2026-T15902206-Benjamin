# Lab 7: O-RAN Near-RT RIC and xApp

## 1. Lab Objectives

In the earlier 5G labs you connected a UE, a gNB, and the 5G Core. This lab adds
the O-RAN control plane and then uses it to observe live radio measurements.

The procedure is:

```text
E2 Setup          gNB is discovered by the Near-RT RIC
→ E42 Setup       xApp connects to the RIC and discovers the gNB
→ KPM Subscription  xApp asks for periodic measurements
→ KPM Indication    measurement reports arrive at the xApp
→ Idle / DL / UL    measured values follow the traffic direction
```

This lab ends when you have compared KPM values across three traffic
conditions. It does **not** cover RAN control: no xApp in this lab changes the
scheduler or any resource allocation. Task 5 asks you to prove that from your
own evidence.

After this lab you should be able to:

1. Distinguish the E2 and E42 interfaces, and name which component sits at each end.
2. Prove from both sides that E2 Setup completed.
3. Trace one identity value from the gNB configuration to the RIC and to the xApp.
4. Distinguish an advertised capability, a received measurement, and a control action.

## 2. Files Produced in This Lab

All four logs come from the same session.

| File | Purpose |
|---|---|
| `lab7-artifacts/ric.log` | Near-RT RIC: E2 Setup reception, accepted RAN Functions. |
| `lab7-artifacts/gnb.log` | gNB: E2 Agent initialization, E2 Setup transmission and response. |
| `lab7-artifacts/xapp-hw.log` | Hello World xApp: E42 Setup and E2 node discovery. |
| `lab7-artifacts/xapp-kpm.log` | KPM xApp: subscription and measurement reports. |

## 3. Prerequisites

This lab follows the default procedures documented by OAI and FlexRIC, so each
tool runs from its own directory: the OAI gNB and UE from
`cmake_targets/ran_build/build`, and the FlexRIC RIC and xApps from
`openair2/E2AP/flexric`.

**Every code block starts with `cd ~/openairinterface5g` and walks to the
directory it needs.** Copy each block whole and it will work; do not paste
just one line of it.

Logs always go to `lab7-artifacts/` in the OAI root. Because both working
directories are three levels below the root, the log paths inside the blocks
are all `../../../lab7-artifacts/`.

### 3.1 Environment requirements

The commands in this lab are the standard ones from the OAI and FlexRIC
documentation, but they have specific environment requirements. They do not run
on any Linux distribution as-is.

| Item | Requirement | How to check |
|---|---|---|
| Distribution | On OAI's supported list (below) | `cat /etc/os-release` |
| gcc (for building FlexRIC) | **10, 12 or 13; must not be 11** | `gcc --version` |
| CMake | 3.16 or newer | `cmake --version` |
| sudo | Required (package install, FlexRIC install, running gNB/UE) | `sudo -v` |
| Docker and Docker Compose | Required (the Core, and Task 4's iperf3 endpoint) | `docker ps` |

### 3.2 environment setup

These steps are required once per machine. If someone has already prepared your
environment, confirm each one rather than running it blindly.

FlexRIC is a git submodule and is **not** present in a fresh clone:

```bash
cd ~/openairinterface5g
git submodule update --init --recursive
ls openair2/E2AP/flexric | head
```

The last command must list source files. An empty directory means the submodule
was not initialized and nothing later in this lab will build.

Build OAI with the E2 Agent enabled. `-I` installs system packages and is
only needed the first time; omit it on later rebuilds:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

Confirm the E2 Agent was actually compiled in:

```bash
cd ~/openairinterface5g
grep '^E2_AGENT' cmake_targets/ran_build/build/CMakeCache.txt
```

You must see `E2_AGENT:STRING=ON`.

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

### 3.3 Confirm the gNB configuration

This lab uses:

```text
ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Confirm that it contains an `e2_agent` section. A stock OAI checkout does
**not** have one, so this block may need to be added:

```bash
cd ~/openairinterface5g
grep -n -A 4 'e2_agent' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

The expected content is:

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`. Its Core-network settings
and its RIC address do not match this teaching environment.

### 3.4 Confirm the UE identity matches the Core

Tasks 3 to 5 need a UE with a PDU session, so the UE credentials must match a
subscriber provisioned in your Core database. Check `ue.conf`:

```bash
cd ~/openairinterface5g
grep -n -A 5 'uicc0' targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

The IMSI, key, and OPc must match the subscriber your Core was provisioned
with. If they do not, the UE will reach `RRC_CONNECTED` but will never obtain
`oaitun_ue1`, and no UE-level KPM report will contain useful values.

## 4. Start the System and Collect Data

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab7-artifacts
```

Writing logs here, rather than to `/tmp`, avoids a common mistake: both the
gNB and the UE run under `sudo`, so the log files they create are owned by
root. If you later write to the same path without `sudo` (for example,
re-running a command and forgetting to add it), the write will fail with a
permission error.

Start the components in this order. Each terminal stays running.

```text
Core (already running) → Terminal A: RIC → Terminal B: gNB
→ Terminal C: UE → Terminal D: xApps → Terminal E: iperf3
```

### 4.2 Terminal A: Near-RT RIC

From the `openair2/E2AP/flexric` directory:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab7-artifacts/ric.log
```

### 4.3 Terminal B: gNB with E2 Agent

Open a new terminal, go to `cmake_targets/ran_build/build`, then run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim \
  --gNBs.plmn_list.mcc 208 \
  --gNBs.plmn_list.mnc 95 \
  --gNBs.tracking_area_code 40960 \
  --gNBs.amf_ip_address.ipv4 192.168.70.132 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab7-artifacts/gnb.log
```

The PLMN, TAC and AMF address in the configuration file are OAI's own CI values
and do not match this course's core, so they are overridden on the command line.
Match these to your own core rather than copying them:

| Parameter | Value in the file | This course's core |
|---|---|---|
| MCC / MNC | 208 / 99 | 208 / 95 |
| TAC | 1 | 40960 |
| AMF address | 192.168.71.132 | 192.168.70.132 |
| gNB's own address | 192.168.71.140 | 192.168.70.129 |

Do not override `gNB_ID = 0xe00`; Task 1 uses it.

> The numbers in the "This course's core" column above are only valid for this
> particular course's Core. If you are running this lab against your own Core,
> or the Core has been rebuilt since the last session, re-check the AMF
> address and the gNB's own address yourself (usually found in the Core's
> configuration, or with `docker inspect`). Do not copy the numbers in this
> guide.

Wait until the gNB reports that the E2 Setup Response was received before
continuing.

> If you restart the RIC at any point, restart the gNB afterwards. The gNB
> sends its E2 Setup Request only at startup, so a new RIC process will not
> know about an already-running gNB.

### 4.4 Terminal C: NR UE

The gNB computes the UE's center frequency from its configuration file at
startup and prints it to its own log. **Check this line first — do not copy
any number that has appeared anywhere in this guide.** The value comes from
the configuration file's `absoluteFrequencySSB`, and it will be different if
you use a different configuration file or a different PRB/band setting:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab7-artifacts/gnb.log
```

You should see a line like this:

```text
[GNB_APP] Command line parameters for OAI UE: -C 3319680000 -r 106 --numerology 1 --band 78 --ssb 516
```

Copy the number after `-C` and use it in place of `<FROM_GNB_LOG>` below, then
open a new terminal, go to `cmake_targets/ran_build/build`, and run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  2>&1 | tee ../../../lab7-artifacts/ue.log
```

### 4.5 Confirm the UE has a PDU session

In Terminal E:

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address. Without this interface, Task 4 cannot be completed.

```text
$ ip -br addr show oaitun_ue1
oaitun_ue1       UNKNOWN        10.0.0.2/24 fe80::22d3:df75:ac02:4ca5/64
UE IP = 10.0.0.2
```

## 5. Submission Format

For every item, submit the screenshot **and** a short explanation.

## 6. Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete the table:

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208    MNC = 99
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```

![t1-s1-identity](screenshots/lab7/t1-s1-identity.png)

> **Setup note:** the stock config had no `e2_agent` block, so I added the
> expected four lines at the end of the file (lines 244–247). I left `gNB_ID`
> unchanged.
>
> The MCC/MNC in the file are 208/99, but my Core (`~/oai-cn5g/conf/config.yaml`)
> serves PLMN **001/01, TAC 1**. OAI v2.4.0 rejects the flat override flags
> from Section 4.3: in a first attempt the gNB log printed `[CONFIG] unknown option:
> --gNBs.plmn_list.mcc` and the AMF override was ignored too. I therefore ran
> the gNB with the indexed form that v2.4.0 accepts:
> `--gNBs.[0].plmn_list.[0].mcc 001 --gNBs.[0].plmn_list.[0].mnc 01
> --gNBs.[0].tracking_area_code 1 --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.132
> --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129
> --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129`.
> With these flags NG Setup succeeded (`gnb.log` line 76, `Received
> NGSetupResponse from AMF`). The runtime PLMN in the E2 messages is
> therefore 001/01, not the 208/99 shown in the file.

The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:

```bash
printf '%d\n' 0xVALUE
```

```text
$ printf '%d\n' 0xe00
3584

gNB_ID in decimal = 3584
```

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?

**Answer:** They are the same integer written in two bases: 0xe00 = 14 × 16² = 3584. The gNB ID is stored as a binary number. The config file writes it in hex, and the E2 Agent copies that number into the Global E2 Node ID (`nb_id = 3584`, `gnb.log` line 97/99) of the E2 Setup Request. The RIC and xApp print the same field in decimal (`Node ID 3584`, `ric.log` line 16). The number is identical, so it names the same gNB. With the PLMN (001.01) and the RAN type (ngran_gNB), it forms the Global E2 Node ID the RIC uses to tell E2 nodes apart.

Scoring: completed table, 3 points; conversion command and output, 2 points;
explanation, 3 points.

### Step 2: gNB-side evidence — 8 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```

Find and record:

```text
E2 Agent initialization: RIC address and port = 127.0.0.1:36421 (line 99)
Line showing E2 SETUP-REQUEST tx = line 110
Line showing E2 SETUP RESPONSE rx = line 137
```

Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:
from the gNB's point of view, what do `tx` and `rx` mean here?

![t1-s2-gnb-e2setup](screenshots/lab7/t1-s2-gnb-e2setup.png)

**Answer:** `tx` (transmit) means the gNB's E2 Agent sent the message. Line 110 shows the gNB sending an E2 SETUP REQUEST to the Near-RT RIC over SCTP at 127.0.0.1:36421. The request carries its Global E2 Node ID (PLMN 001/01, nb_id 3584, ngran_gNB) and the RAN Functions it supports, from the SM plugins loaded at lines 101–108. `rx` (receive) means the gNB got a message back. Line 137 shows the RIC's E2 SETUP RESPONSE arriving at the gNB. Line 138 matches the two by transaction ID (request 0 ↔ response 0). Seen from the gNB, the request went out and the answer to that request came back, so the E2 connection is set up from the gNB's side.

Scoring: screenshot, 3 points; three fields, 2 points; explanation, 3 points.

### Step 3: RIC-side evidence and why both sides are needed — 9 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

Record:

```text
RIC E2 SETUP-REQUEST rx = line 16
PLMN reported by the RIC = 001.01 (printed as "  1. 1", MCC 001 / MNC 01)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ID 2, ORAN-E2SM-KPM (line 17)
```

![t1-s3-ric-e2setup](screenshots/lab7/t1-s3-ric-e2setup.png)

Complete this table:

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log` line 110: `[E2-AGENT]: E2 SETUP-REQUEST tx` | The E2 Agent started, connected to the RIC at 127.0.0.1:36421 (line 99) and sent its identity and RAN Functions. It does not show that anything arrived. |
| RIC receives E2 Setup Request | `ric.log` line 16: `E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584 RAN type ngran_gNB` | The request reached the RIC and was decoded. The RIC now knows this E2 node: PLMN 001/01, Node ID 3584, gNB. |
| RIC accepts advertised RAN Function(s) | `ric.log` lines 17–24: `Accepting RAN function ID 2 … ORAN-E2SM-KPM`, ID 3 RC, 142–148 | The RIC matched each advertised RAN Function with a Service Model it had loaded (`ric.log` lines 5–12) and accepted all 8. KPM (ID 2) is now available for xApp subscriptions. |
| gNB receives E2 Setup Response | `gnb.log` line 137: `E2 SETUP RESPONSE rx`, and line 138: transaction ID 0 ↔ 0 | The RIC's answer came back to the gNB and matches its request. The procedure is complete in both directions. |

Briefly answer:

1. Does the Node ID in the RIC log match the decimal value you computed in
   Step 1? What does that match prove?

   **Answer:** Yes. The RIC reports `Node ID 3584`, and `printf '%d\n' 0xe00` gives 3584. So the E2 node the RIC registered is the gNB I started with `gNB_ID = 0xe00`. The ID travelled unchanged from the config file through the gNB's E2 Agent (`nb_id = 3584`, `gnb.log` line 99) into the E2 Setup Request decoded by the RIC. The PLMN (001.01) and the RAN type (ngran_gNB) also match the running gNB. Both logs therefore describe the same gNB, not some other E2 node.

2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup
   completed?

   **Answer:** `tx` only means the E2 Agent handed the message to its SCTP socket. It says nothing about whether the message arrived, was decoded, or was accepted. The RIC could have been down, unreachable, or could have rejected the request (E2 Setup Failure, or RAN Functions not accepted). E2 Setup is a request/response procedure, so completion needs proof from the other side and the return path: the RIC's `rx` with the matching Node ID (`ric.log` line 16), its acceptance of the RAN Functions (lines 17–24), and the gNB's `E2 SETUP RESPONSE rx` with the matching transaction ID (`gnb.log` lines 137–138). Only the logs from both ends together prove that the procedure completed.

Scoring: screenshot, 2 points; five fields, 2 points; completed table, 2 points;
two explanations, 3 points.

## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points

Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.

| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |

Record:

```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148
```

![t2-xapp-hw](screenshots/lab7/t2-xapp-hw.png)

The highlighted lines in `xapp-hw.log` are:
- line 22 `E42 SETUP-REQUEST tx` and line 23 `E42 SETUP-RESPONSE rx`
- line 25 `Connected E2 nodes = 1`
- line 26 `E2 node 0 info: nb_id 3584, mcc 1, mnc 1, mnc_digit_len 2, ran_type ngran_gNB` (PLMN 001/01, RAN type gNB)
- line 27, the supported RAN Function IDs

On the RIC side the same exchange is `ric.log` lines 25–27 (`[iApp]: E42 SETUP-REQUEST rx`, `E42 SETUP-RESPONSE tx`, `Registered E2 nodes = 1`).

Briefly answer below the screenshot:

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places
   does this one configured value now appear in?

   **Answer:** Yes. The xApp reports `nb_id 3584`, the same as the RIC's `Node ID 3584` and `printf '%d
' 0xe00` = 3584. The one configured value `gNB_ID = 0xe00` now appears in three places:
   1. **The gNB**: config file line 9 (`gNB_ID = 0xe00`), and in `gnb.log` line 97/99 as `nb_id = 3584`, inside the E2 Setup Request the E2 Agent sends.
   2. **The Near-RT RIC**: `ric.log` line 16, `E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584`.
   3. **The xApp**: `xapp-hw.log` line 26, `E2 node 0 info: nb_id 3584`.

   The PLMN (001/01) and RAN type (ngran_gNB) also match in all three. So the node the xApp discovers is the gNB I configured.

2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at
   each end.

   **Answer:** In O-RAN, xApps run on the Near-RT RIC platform. The RIC owns the E2 connections to every E2 node. It keeps the list of nodes and their accepted RAN Functions, routes and maps subscriptions (the xApp's `RIC_REQ_ID 1` became `1022` towards the gNB), and splits incoming indications across xApps. With this design many xApps can share one gNB, and one xApp can reach many gNBs, without each gNB keeping a connection per xApp. The xApp learns about the gNB only from the RIC: `Connected E2 nodes = 1` comes from the E42 Setup Response.
   - **xApp ↔ Near-RT RIC: E42.** FlexRIC's northbound interface, served by the RIC's iApp on 127.0.0.1:**36422** (`xapp-hw.log` line 4, `ric.log` line 14). In O-RAN terms this is the RIC's internal xApp API.
   - **Near-RT RIC ↔ gNB (E2 Agent): E2** (E2AP over SCTP) on 127.0.0.1:**36421** (`gnb.log` line 99, `ric.log` line 3).

Scoring: screenshot with four items, 12 points; two explanations, 3 points.

## 8. Run One KPM Measurement Session (data collection, not graded)

Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.

### 8.1 Build the KPM monitoring xApp

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

### 8.2 Prepare the traffic generator

In Terminal E, start the iperf3 server inside the external DN container and find
its current address:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```

`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.

Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:

```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

```text
External DN IP = 192.168.70.135
UE IP = 10.0.0.2
```

(Saved in `lab7-artifacts/iperf-env.txt`; the iperf3 server printed `LISTEN 0 4096 *:5201`.)

> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.

### 8.3 Run the 100-second measurement

In Terminal D, start the KPM xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```

Then follow this timeline in Terminal E:

| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |

`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.

**Save both iperf3 summaries**; Task 4 needs them.

**My run.** A script started the xApp and the two iperf3 runs from one
terminal (Terminal E variables in the same shell). Times are measured from the
xApp start:

| Phase | Planned | Actual | KPM reports (≈1 per second) |
|---|---|---|---|
| Idle | 0–15 s | 0–17 s | #2–#14 (all KPIs 0); #1 is the first partial report |
| DL `iperf3 -B 10.0.0.2 -c 192.168.70.135 -R -t 30` | ~15 s | 16.9 s → 84.2 s | #22–#80 (`RRU.PrbTotDl` 63–80 % from #24 on) |
| gap | — | 84 s → 86 s | #81–#89 (back to ≈0) |
| UL `iperf3 -B 10.0.0.2 -c 192.168.70.135 -t 30` | ~55 s | 85.8 s → 143.5 s | #90–#101 (`RRU.PrbTotUl` 83–105 % from #91 on) |

The DL run took about 67 s instead of 30 s. On this overloaded VM the
UE↔DN round-trip time was about 0.8 s (`ping` avg 832 ms), so iperf3's control
exchange and the reverse-mode test end were slow. I started the UL run
right after DL finished, so the xApp's 100 s window ended during the UL run.
It still contains 12 UL reports. The three conditions are cleanly separated in
time.

iperf3 summaries (`lab7-artifacts/iperf-dl.txt`, `iperf-ul.txt`):

```text
DL (-R): [  5]   0.00-30.66  sec  2.96 MBytes   808 Kbits/sec    0   sender
         [  5]   0.00-30.01  sec  1015 KBytes   277 Kbits/sec        receiver
UL:      [  5]   0.00-30.02  sec  5.33 MBytes  1.49 Mbits/sec    0   sender
         [  5]   0.00-38.41  sec  2.93 MBytes   641 Kbits/sec        receiver
```

### 8.4 Searching the log afterwards

```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```

> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.

## 9. Task 3: KPM Subscription and Indication — 20 points

This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.

### Step 1: Subscription evidence — 10 points

Find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

Record:

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM (KPM, built as KPM_V2_03), the
                                  RAN Function accepted at ric.log line 17
```

![t3-s1-subscription](screenshots/lab7/t3-s1-subscription.png)

`xapp-kpm.log` line 26 is `[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 RIC_REQ_ID 1`, and line 27 is `[xApp]: SUBSCRIPTION RESPONSE rx`. Line 28 adds `Successfully subscribed to RAN_FUNC_ID 2`. In my run the xApp sent one request/response pair, then a delete at the end (lines 1129 and 1141). The same subscription can be seen forwarded by the RIC (`ric.log` line 38) and received by the gNB (`gnb.log` line 1240, `RIC_SUBSCRIPTION_REQUEST rx RAN_FUNC_ID 2 RIC_REQ_ID 1022`).

Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?

**Answer:** E2 Setup only proves a **capability**. The gNB advertised that it can run E2SM-KPM, and the RIC registered that. No measurement is configured and nothing is reported yet. The subscription adds an **active, specific job**:
- **Who and what:** a specific xApp (xApp ID 9) asked for a specific report. The action definition carries the report style, the list of metrics (DRB.UEThpDl/Ul, RRU.PrbTotDl/Ul, …), the UE filter (the gNB evaluates `Condition NSSAI (1, ffffff)`, `gnb.log` lines 1242+) and the reporting period (1 s).
- **End-to-end path:** the request went xApp → RIC over E42 and RIC → gNB over E2. The RIC mapped the xApp's `RIC_REQ_ID 1` to `1022` towards the gNB.
- **Acceptance:** the gNB accepted that exact request and the response came back to the xApp. The E2 node is now committed to producing reports, and the RIC knows where to route them.

Scoring: screenshot, 4 points; two fields, 2 points; explanation, 4 points.

### Step 2: KPM Indication evidence — 10 points

Find one **UE-level** report containing:

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```

The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do
not use them for this lab.

Submit one screenshot showing `KPM ind_msg` and at least two KPI values.
Briefly answer:

![t3-s2-kpm-indication](screenshots/lab7/t3-s2-kpm-indication.png)

Report #58 (`xapp-kpm.log` lines 657–666), taken during the DL run: `UE ID type = gNB, amf_ue_ngap_id = 6`, `DRB.UEThpDl = 671.96 [kbps]`, `DRB.UEThpUl = 17.86 [kbps]`, `RRU.PrbTotDl = 75 [%]`, `RRU.PrbTotUl = 21 [%]`. In this run all 101 indications are UE-level reports for the single UE (`ran_ue_id = 3`). No `CARR.PDSCHMCSDist` cell-level reports were printed.

1. What does the arrival of a KPM Indication prove that a Subscription
   Response alone does not?

   **Answer:** A Subscription Response is only an acknowledgement, a promise that the gNB accepted the job. The arrival of a RIC Indication proves the job actually runs. The gNB's E2 Agent read real per-UE counters from its MAC/RLC/PDCP layers, encoded them as an E2SM-KPM indication message and sent it over E2. The RIC routed it over E42 to the subscribed xApp, which decoded it. The full data path gNB → RIC → xApp works. Because 101 indications arrived about 1 s apart (lines 30 to 1131), it also shows that the reporting is periodic for the whole subscription.

2. Which two KPI values did you pick, and what does each measure?

   **Answer:**
   - **`DRB.UEThpDl` = 671.96 kbps:** the UE's downlink throughput on its data radio bearers. It is the data volume delivered to this UE in DL divided by the active transmission time during the reporting period (3GPP TS 28.552 "average DL UE throughput").
   - **`RRU.PrbTotDl` = 75 %:** total downlink PRB usage, the share of available DL Physical Resource Blocks the scheduler allocated during the period.

   The first is a user-plane rate. The second is the radio resource cost of carrying that rate. (`DRB.UEThpUl` = 17.86 kbps in the same report is the UL counterpart, carrying mostly TCP ACKs during this DL test.)

Scoring: screenshot, 4 points; two explanations, 6 points.

## 10. Task 4: Idle, DL and UL Comparison — 25 points

All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.

### Step 1: The three-condition table — 10 points

Select one representative UE-level report per condition and complete:

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | 0.00 kbps | 0.00 kbps | 0 % | 0 % | #10 (`xapp-kpm.log` line 129) |
| DL (`-R`) | 671.96 kbps | 17.86 kbps | 75 % | 21 % | #58 (line 657) |
| UL (no `-R`) | 20.90 kbps | 780.75 kbps | 1 % | 99 % | #98 (line 1097) |

![t4-idle-report](screenshots/lab7/t4-idle-report.png)

Each report is representative of its phase. Idle reports #2–#14 are all 0. DL reports #24–#80 have `UEThpDl` of about 160–800 kbps and `PrbTotDl` of 63–80 %. UL reports #91–#101 have `UEThpUl` of 330–780 kbps and `PrbTotUl` of 83–99 %. Report #100 shows 105 %, which looks like a counter or rounding artefact of the gNB's PRB accounting, so I did not use it as the representative.

Scoring: completed table with three conditions, 7 points; report numbers
identified, 3 points.

### Step 2: Downlink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the DL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is downlink.

![t4-s2-dl](screenshots/lab7/t4-s2-dl.png)

**Answer:** Report #58 falls in the middle of the `-R` run (reports #22–#80). The downlink KPIs are the ones that rise. `DRB.UEThpDl` jumps from 0 (idle) to **671.96 kbps**, about 37× the UL value (17.86 kbps). `RRU.PrbTotDl` goes from 0 % to **75 %**: the scheduler spends most DL PRBs on this UE. `DRB.PdcpSduVolumeDL = 1 Mb` while the UL volume stays at 0. The iperf3 summary confirms the direction. In reverse mode the remote host (`192.168.70.135`, the external DN) is the **sender** and the UE (10.0.0.2) is the **receiver**, at 277 kbit/s average over 30 s. The small UL value and the 21 % UL PRB use are the TCP ACKs and HARQ/CSI feedback going back. The KPM throughput is higher than iperf3's 30 s average because KPM measures over 1 s windows, counting only active transmission time, at the RLC/PDCP layer.

### Step 3: Uplink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the UL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is uplink.

![t4-s3-ul](screenshots/lab7/t4-s3-ul.png)

**Answer:** Report #98 falls in the UL run (reports #90–#101). The pattern is now reversed. `DRB.UEThpUl` = **780.75 kbps**, about 37× the DL value (20.90 kbps). `RRU.PrbTotUl` = **99 %**, so the uplink is saturated, while `RRU.PrbTotDl` falls to **1 %**. The iperf3 summary without `-R` shows the UE as the **sender** (5.33 MB, 1.49 Mbit/s offered) and the DN side as the **receiver** (2.93 MB, 641 kbit/s). Data flows UE → gNB → UPF → DN, which is uplink. The remaining 20.9 kbps DL is TCP ACKs from the DN plus DL control signalling.

### Step 4: Comparison — 3 points

Compare the three rows. State which KPI changed most clearly in each direction.

Two results are expected and are not errors:

- Values in the opposite direction are not zero. TCP acknowledgements, HARQ
  feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more
  downlink than uplink resources.

Do not expect the KPM throughput and the iperf3 throughput to be numerically
equal. They are measured at different layers over different time windows.

**Answer:**
- **DL run:** `DRB.UEThpDl` (0 → 672 kbps) and `RRU.PrbTotDl` (0 → 75 %) changed most. UL values stay small (ACKs only).
- **UL run:** the clearest change is **`RRU.PrbTotUl` (0 → 99 %)**, with `DRB.UEThpUl` 0 → 781 kbps. DL PRB use drops to 1 %.
- **Idle:** every KPI is 0. The only traffic is occasional signalling (e.g. reports #15–#21 show a few kbps and short UL PRB bursts when the TCP connection opens).

Both expected effects are present:
1. **Opposite direction is not zero:** 17.86 kbps UL during DL, and 20.90 kbps DL during UL.
2. **The uplink is the scarcer resource:** to carry a throughput similar to DL, the UL needed **99 %** of its PRBs, while DL needed only about 75 %. That is the TDD effect: this configuration has far more DL slots than UL slots, so each UL bit costs more of the available resources.

In my run the absolute *throughput* numbers did not show "UL lower than DL". The iperf3 DL receiver average (277 kbit/s) is even below UL (641 kbit/s). The reason is not the radio but the overloaded VM. RF-simulator, Core and xApps share 6 vCPUs, the UE↔DN RTT was about 0.8 s, and so the TCP flows were limited by RTT and window size, not by the air interface. The DL TCP sender (inside the DN container, `-R`) never opened its window far enough to fill the DL, which is why DL PRBs stayed at about 75 %. The UL flow did fill its smaller resource (99 %). The PRB-usage KPIs therefore give the reliable comparison here.

## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points

### Step 1: Draw the full MSC — 7 points

Draw a Message Sequence Chart with **three** lifelines, in this order:

```text
KPM xApp        Near-RT RIC        gNB (E2 Agent)
```

Include these messages in the correct order and direction:

1. E2 Setup Request
2. E2 Setup Response
3. E42 Setup Request
4. E42 Setup Response
5. RIC Subscription Request (RAN_FUNC_ID 2)
6. RIC Subscription Response
7. RIC Indication carrying a KPM report (mark that it repeats periodically)

Label every message with your own evidence: a log file and a line number.
You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 3 points; correct directions and endpoints, 2 points;
evidence labelled on every message, 2 points.

![t5-msc](screenshots/lab7/t5-msc.png)

The same MSC in Mermaid (evidence = file and line, all from the same session):

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)
    Note over R,G: E2 interface (SCTP 127.0.0.1:36421)
    G->>R: 1. E2 Setup Request (PLMN 001/01, Node ID 3584)<br/>gnb.log L110 tx / ric.log L16 rx
    R->>G: 2. E2 Setup Response (RAN Fn 2,3,142-148 accepted)<br/>ric.log L17-24 / gnb.log L137 rx
    Note over X,R: E42 interface (127.0.0.1:36422)
    X->>R: 3. E42 Setup Request<br/>xapp-kpm.log L22 tx / ric.log L35 rx
    R->>X: 4. E42 Setup Response (1 E2 node)<br/>ric.log L36 tx / xapp-kpm.log L23 rx
    X->>R: 5a. RIC Subscription Request (RAN_FUNC_ID 2)<br/>xapp-kpm.log L26 tx
    R->>G: 5b. RIC Subscription Request (RAN_FUNC_ID 2, RIC_REQ_ID 1022)<br/>ric.log L38 tx / gnb.log L1240 rx
    G->>R: 6a. RIC Subscription Response (not printed by gNB/RIC)
    R->>X: 6b. RIC Subscription Response<br/>xapp-kpm.log L27 rx, L28 subscribed
    loop every ~1 s (101 reports)
        G->>R: 7a. RIC Indication (E2SM-KPM)
        R->>X: 7b. RIC Indication: KPM ind_msg<br/>xapp-kpm.log L30 (#1) ... L657 (#58 DL) ... L1097 (#98 UL) ... L1131 (#101)
    end
    rect rgb(255, 230, 230)
    X--)R: RIC Control Request (E42): NOT OBSERVED
    R--)G: RIC Control Request (E2, e.g. E2SM-RC): NOT OBSERVED<br/>grep -i control on all 3 logs = 0 matches
    end
    X->>R: RIC Subscription Delete<br/>xapp-kpm.log L1129 tx / L1141 rx
    R->>G: RIC Subscription Delete Request<br/>gnb.log L1371 rx
```

The subscription and indication are drawn as two hops (xApp↔RIC over E42, RIC↔gNB over E2) because the RIC relays them. The gNB and RIC do not print a line for each indication or for the subscription response, so the xApp log carries the evidence for those hops.

### Step 2: Separate capability, data and control — 5 points

Complete this table. Every row needs a specific log line as evidence.

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | **True** (capability) | `ric.log` line 17: `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM`. Also `xapp-hw.log` line 27: `supported RAN function's IDs:, 2, …` |
| The RIC knows this gNB exists | **True** (registration) | `ric.log` line 16: `E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584 RAN type ngran_gNB`, and line 27: `Registered E2 nodes = 1`. Also `xapp-hw.log` line 26: `E2 node 0 info: nb_id 3584 …` |
| An xApp receives KPM measurements from this gNB | **True** (data) | `xapp-kpm.log` line 30: `1 KPM ind_msg …`, up to line 1131 (`101 KPM ind_msg`). For example line 663: `DRB.UEThpDl = 671.96 [kbps]` in report #58 |
| An xApp changed the gNB scheduler | **False** (no control) | No RIC Control Request anywhere: `grep -i control` over `xapp-kpm.log`, `ric.log` and `gnb.log` returns no match (exit code 1, screenshot below). The only E2AP procedures the gNB received after setup are `RIC_SUBSCRIPTION_REQUEST` (`gnb.log` line 1240) and `RIC_SUBSCRIPTION_DELETE_REQUEST` (line 1371). The RC function (ID 3) was accepted (`ric.log` line 18) but never subscribed to or used. |

![t5-no-control](screenshots/lab7/t5-no-control.png)

### Step 3: The message that never appeared — 3 points

On your MSC from Step 1, mark the position where a **RIC Control Request**
would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.

Briefly answer: which log line proves that KPM data reached the xApp, and which
**absent** event proves that no RAN control took place? Explain why the absence
of that event is legitimate evidence in this lab.

**Answer:** The red dashed arrows in the MSC above (after the indication loop, before the subscription delete) mark where a RIC Control Request would appear.

- **KPM data reached the xApp:** `xapp-kpm.log` line 30, `1 KPM ind_msg latency = …`, followed by real decoded values. For example report #58, lines 657–666: `DRB.UEThpDl = 671.96 [kbps]`, `RRU.PrbTotDl = 75 [%]`.
- **The absent event:** a **RIC Control Request** (with its Control Acknowledge). It would go xApp → RIC over E42 and RIC → gNB over E2, typically on the RC service model (RAN Function 3). It appears in none of the three logs. Neither does a subscription or control on RAN_FUNC_ID 3.
- **Why the absence counts as evidence:**
  1. *The logging is complete for this kind of event.* The same processes, in the same session, logged every other E2AP/E42 procedure at both ends: E2 setup (`gnb.log` lines 110/137, `ric.log` line 16), E42 setup (`ric.log` lines 35–36), subscription (`ric.log` line 38, `gnb.log` line 1240) and subscription delete (`gnb.log` line 1371). FlexRIC logs control messages in the same way, so a control procedure would have left a line.
  2. *The logs cover the whole run* without gaps, from E2 setup to the subscription delete when the xApp exited.
  3. *The xApp we ran cannot send control.* `xapp_kpm_moni` is a monitor: it only subscribes to KPM (RAN_FUNC_ID 2), prints indications and unsubscribes.
  4. *The KPIs move only with the traffic.* PRB use changed exactly when iperf3 started and stopped, and dropped back to about 0 between runs (reports #81–#89). No other actor changed the allocation.

  So here we have **capability** (E2 Setup), **data** (KPM indications) and **no control**. The xApp observed the RAN but did not change it.

## 12. Total

| Task | Points |
|---|---:|
| Task 1: E2 Setup and gNB identity | 25 |
| Task 2: E42 Setup and E2 node discovery | 15 |
| Task 3: KPM subscription and indication | 20 |
| Task 4: Idle, DL and UL comparison | 25 |
| Task 5: Full procedure and its boundary | 15 |
| **Total** | **100** |

## 13. Clean Up

Stop the components in reverse order: xApp, UE, gNB, RIC. The Core may stay
running.

## 14. When It Doesn't Work: Problems Caused by Environment Differences

The commands in this lab are the standard ones from OAI and FlexRIC
documentation, and should run as-is in a clean environment. But if your
machine also has other software installed, the following issues are the most
common. Work through them from top to bottom:

1. **gcc version mismatch.** Distributions such as Ubuntu 22.04 ship gcc 11 by
   default, and FlexRIC explicitly rejects gcc-11 (see Section 3.1). Switch
   compiler as described in section 1.1.1 of the FlexRIC README. **After
   switching, you must `rm -rf build` before re-running `cmake`**, or CMake
   will reuse the compiler cached from the previous run and the switch will
   have no effect.

2. **A leftover process is holding a port.** This usually happens when a
   previous gNB or UE was not shut down, and the new one fails to start with
   `Address already in use` (typically UDP `2152`). Check for leftover
   processes before starting:

   ```bash
   pgrep -af 'nr-softmodem|nr-uesoftmodem'
   ```

   If something is still running, stop it with `sudo pkill -f nr-softmodem` /
   `sudo pkill -f nr-uesoftmodem` and try again.

3. **The container IP is different from last time.** Docker assigns
   `oai-ext-dn`'s IP (and other containers') at startup, and it can change
   after the Core restarts or the container is rebuilt. This guide already
   handles that with the `$EXT_DN_IP` and `$UE_IP` variables (see Section 8.2),
   but if you split the commands across terminals, the variables will not
   follow you — re-run `echo` to confirm they are still set.

4. **`sudo` asks for a password.** On most teaching machines `sudo` is not
   passwordless. Be ready to type your password when starting the gNB, the UE,
   or running `cmake --install`. If a command appears to hang with no output,
   check whether it is waiting for a password rather than assuming it is
   frozen.

5. **E2 Setup, E42 Setup, and the KPM subscription all look fine, but
   `ping`/`iperf3` do not work at all.** If your machine also runs other
   software that modifies the Linux routing table, iptables, or nftables rules
   (container networking platforms, VPNs, virtualization environments, and
   similar), downlink packets returning to the host can be routed incorrectly
   instead of being delivered to the local `oaitun_ue1` interface. In this
   case, the control plane (E2/E42/subscription) will look completely normal,
   because none of that traffic uses this path — only the actual user-plane
   data fails. A first check:

   ```bash
   ip route get <the UE's IP address>
   ```

   If the result does not point to `oaitun_ue1`, or you know the host is
   running other network management tools (Kubernetes, container networking,
   a VPN client, etc.), this usually requires a change to the host's routing
   rules — it is not an OAI or FlexRIC problem. Ask your TA or system
   administrator for help; do not modify the system's routing configuration
   yourself.

6. **SELinux/AppArmor blocks a socket or the tun interface.** A few
   distributions enable stricter mandatory access control by default, which
   can prevent the rfsimulator socket from being created, or block creation of
   `oaitun_ue1`. If you see a permission-related `Permission denied` in a log
   even though you are sure you used `sudo`, check `dmesg | grep -i avc` or
   `journalctl -b | grep -i apparmor` for related entries.
