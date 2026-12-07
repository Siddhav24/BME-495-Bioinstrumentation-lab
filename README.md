# BME-495 Bioinstrumentation Lab

This repository contains LabVIEW projects and VIs developed for BME-495 Bioinstrumentation.

---

## Lab 1: Bioinstrumentation Amplifier Characteristics

**Objectives:**
- Use the NI CompactDAQ system (NI cDAQ-9174 chassis + NI 9215 analog input module) and LabVIEW software to test the operation of the ETH-256 Instrumentation amplifier.
- Measure characteristic performance of the amplifier (baseline noise, gain error, saturation limit, and filter performance) relative to the manufacturer’s specification.
- Collect measurement data to a file for data analysis.

### Front Panel & Block Diagram

#### 1. X500 Gain Cutoff
<img width="368" height="268" alt="X500 Gain Cutoff" src="https://github.com/user-attachments/assets/571c8272-6344-431c-9e2a-f4946b373c04" />

#### 2. For 50 Hz LPF
<img width="575" height="363" alt="50Hz LPF" src="https://github.com/user-attachments/assets/c01ec6b1-44ad-46e1-96c0-597f16abf97f" />

#### 3. For 10 kHz LPF
<img width="559" height="370" alt="10kHz LPF" src="https://github.com/user-attachments/assets/3b7ccbc8-4296-4a1c-9109-cb174dd82b4a" />

#### Lab 1 Block Diagram
<img width="619" height="388" alt="Lab 1 Block Diagram" src="https://github.com/user-attachments/assets/29c318da-3bf8-4710-ac5d-d109fafea50e" />

#### Final Block Diagram
<img width="619" height="393" alt="Final Block Diagram" src="https://github.com/user-attachments/assets/fd5028d9-2a2b-485c-b218-d5f574ea9543" />

---

## Lab 2: The Electrocardiogram (ECG)

**Objectives:**
- Examine the adequate sampling rate for accurate representation of ECG analog signal.
- Characterize and quantify the PQRST waveform and statistically analyze the data across subjects and compare them to standard values.
- Analyze and quantify electrode-skin and motion artifacts for each team member.

### Front Panel & Block Diagram

#### Lab 2 Block Diagram
<img width="924" height="955" alt="Lab 2 Block Diagram" src="https://github.com/user-attachments/assets/5154aca9-c115-40b8-b3e2-d56aa32ac2ec" />

#### Lab 2 Front Panel
<img width="1002" height="942" alt="image" src="https://github.com/user-attachments/assets/936cf6c2-429a-4223-a107-b6c67256ca64" />

---

---

## Lab 3: The Electromyogram (EMG)

**Objectives:**

- Use the ETH-256C biopotential amplifier and C-ISO-256 isolated headstage to acquire surface EMG signals from the forearm flexor muscles.
- Develop a LabVIEW-based acquisition, conditioning, and analysis system for EMG measurements.
- Quantify the relationship between muscle force and EMG activity using RMS, ARV, and IEMG.
- Analyze EMG signals in both the time and frequency domains.
- Investigate frequency spectrum changes associated with muscle fatigue.

### Front Panel & Block Diagram

#### Lab 3 Block Diagram

<img width="468" height="312" alt="Lab 3 Block Diagram" src="https://github.com/user-attachments/assets/4567d06f-082d-4dc2-a61f-9b964eab2c6b" />

#### Bandpass Filter Configuration

<img width="701" height="647" alt="Bandpass Filter" src="https://github.com/user-attachments/assets/aff5ff00-c9d8-463a-b1d9-23eeda830879" />

#### Bandstop Filter Configuration

<img width="701" height="647" alt="Bandstop Filter" src="https://github.com/user-attachments/assets/1361f4db-30e5-4fed-b4c6-a84040d72b7a" />

#### Spectral Measurements Configuration

<img width="701" height="647" alt="Spectral Measurements Configuration" src="https://github.com/user-attachments/assets/c2fbfe65-ea7d-4222-9a1e-622b858eeff4" />

---

### Experimental Setup

#### Electrode Placement

- Green lead (Ground): Wrist
- Red lead (+): Upper forearm flexor muscle
- Black lead (-): Middle forearm

<img width="701" height="647" alt="Electrode Placement" src="https://github.com/user-attachments/assets/25dd3dab-b853-4bae-92c8-201492f58d38" />

---

### Representative EMG Signals

#### Resting Condition

<img width="524" height="315" alt="Resting EMG" src="https://github.com/user-attachments/assets/6712a438-f59a-4d76-a76d-c2154c59dc72" />

#### Low Muscle Contraction

<img width="524" height="316" alt="Low Contraction EMG" src="https://github.com/user-attachments/assets/b578dbbf-1376-4308-9022-ceb8ae865a2d" />

#### Maximum Muscle Contraction

<img width="646" height="387" alt="Maximum Contraction EMG" src="https://github.com/user-attachments/assets/c5caf1c8-9ea7-407d-8b1d-e83fbeaa81f2" />

#### Muscle Fatigue

<img width="646" height="389" alt="Fatigue EMG" src="https://github.com/user-attachments/assets/e8116a48-fc43-49cd-a792-7959b541f8a0" />

---

### Results Summary

| Condition | RMS (V) | ARV (V) | IEMG (V·s) | Median Frequency (Hz) |
|------------|------------|------------|------------|------------|
| Resting | 0.1644 | 0.0812 | 0.0731 | 60 |
| Low Contraction | 0.1719 | 0.0990 | 0.0891 | 87 |
| Fatigue | 0.1693 | 0.0988 | 0.0889 | 61 |
| Maximum Contraction | 0.2072 | 0.1456 | 0.1310 | 80 |

---

### Key Findings

- EMG amplitude increased with contraction intensity.
- RMS, ARV, and IEMG increased as motor unit recruitment increased.
- Maximum contraction produced the highest EMG amplitude and signal power.
- Spectral power increased during muscular activation.
- Median frequency decreased from 87 Hz during contraction to 61 Hz during fatigue.
- Frequency-domain analysis provided a more sensitive measure of fatigue than visual inspection of the EMG waveform.
