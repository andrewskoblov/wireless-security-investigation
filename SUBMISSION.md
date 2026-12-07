# Wireless Security Investigation Lab

Prepared for submission by Andrew Skoblov.

This report analyzes synthetic evidence from Riverside Community College (RCC). The notebook contains the evidence, the incident analysis, and the simulator output. AI assistance was used to draft the worked analysis.

## Part 1 — Incident triage

| Incident | Finding | Evidence and limitation | Next artifact |
| --- | --- | --- | --- |
| I1, Library credentials prompt | Malicious association | I1-R1 and I1-R5 tie the client's connection to an open BSSID absent from the AP inventory. I1-R2 reports a credentials prompt and I1-R4 records no matching RADIUS requests. A misconfigured event AP is a weaker explanation. Credential disclosure and traffic relaying remain unverified. | Screenshot and URL of the observed prompt. |
| I2, unexpected café egress | Accidental association | I2-R1 records auto-join to a saved profile. I2-R2 identifies the nearby café, I2-R3 records campus congestion and a client-initiated disconnect, and I2-R4 confirms a TLS session from café egress. An impersonating AP is possible, but the records favor ordinary auto-join. | Managed-device wireless profile and auto-join audit. |
| I3, Science Hall outage | Insufficient evidence | I3-R1 and I3-R2 establish disruption. I3-R3 documents the wireless sensor outage, and I3-R5 records contemporaneous switch events. An infrastructure fault remains plausible. I3-R4 is a rumor and cannot establish jamming. | SCI-SW-2 interface counters and event logs for the incident window. |
| I4, duplicate printer address | Identity theft (MAC spoofing) | I4-R2 shows concurrent use across buildings. I4-R3 and I4-R5 distinguish the Library session's Windows fingerprint from the registered fixed printer. I4-R4 documents admin-subnet attempts. A misconfigured duplicate MAC is possible, and successful access remains unverified. | Firewall allow/deny records for the Library session. |

I3 illustrates the difference between observing service disruption and attributing its cause. The missing telemetry in I3-R3 limits any conclusion about forged management frames or RF interference.

## Part 2 — Control selection

The initial bundle cost **69 of 75 points**. It included C1, C2, C6, C8, C9, and C11. The simulator rated six scenarios Prevented and two Reduced. Replacing endpoint protection (C9, 12 points) with guest isolation (C12, 10 points) raised S8 from Reduced to Prevented. C11 already gave S7 the strongest simulator outcome.

| Revised control | Cost | Simulator effect | Residual risk |
| --- | ---: | --- | --- |
| C1 — WPA2/WPA3-Enterprise | 35 | Prevents unauthorized staff access (S1), protects payload confidentiality (S2), and blocks gaining access by copying a MAC alone (S4). Enables C2 and C8 in this bundle. | Stolen credentials and compromised endpoints. |
| C2 — RADIUS certificate validation | 8 | With C1, prevents the modeled credential lure for managed clients (S3). | Unmanaged clients and clients with misconfigured trust. |
| C6 — Change factory defaults | 3 | Prevents factory-default admin logins (S5). | Other management-interface weaknesses. |
| C8 — Protected Management Frames | 6 | Reduces forged deauthentication disruption for capable clients (S6). | Legacy clients and RF jamming. |
| C11 — Disable open-network auto-join | 5 | Prevents automatic association with the saved café network (S7). | Manual connections and unmanaged devices. |
| C12 — Guest isolation | 10 | Prevents the guest device from reaching internal targets (S8). | Malware can still use permitted internet connectivity. |
| **Total** | **67** | **7 Prevented, 1 Reduced, 0 Not addressed, 0 Detected** | **S6 remains the largest modeled residual risk.** |

Hiding an SSID (C5) changes none of the eight outcomes when tested by itself. Authentication controls who can join. S2's label of Prevented is generous in a real deployment because a passive observer can still collect encrypted frames and visible metadata. Encryption protects the payload under the scenario's assumptions.

## Independent model check

Llama 3.2 3B Instruct was run locally through llama.cpp with structured JSON output. The notebook includes the captured comparison tables. The original Colab cells still support a fresh Ollama run.

| Incident | Model category | Model records |
| --- | --- | --- |
| I1 | insufficient evidence |  |
| I2 | malicious association | I2-R1, I2-R2, I2-R4 |
| I3 | insufficient evidence |  |
| I4 | malicious association | I4-R1, I4-R2, I4-R3, I4-R4 |

The model agreed on I3, though its citation list was empty and its next-artifact suggestion relied on the offline sensor in I3-R3. Its I2 claim that non-campus egress indicated unauthorized access went beyond I2-R1 and I2-R4, which show a saved-profile auto-join and a TLS connection to the payroll portal. In I1 the model overlooked the combination of the open campus-name BSSID and the credential prompt (I1-R1, I1-R2, I1-R5). For I4, it identified suspicious behavior but chose malicious association, while the concurrent address and printer fingerprint mismatch support MAC spoofing (I4-R2, I4-R3, I4-R5).

The model chose C1, C8, C9, C10, C11, C12 and stated a cost of 84. The menu prices give 86 points. This exceeds the 75-point budget, so the model bundle is infeasible. Both worked bundles and the model omitted C5. A separate C5-only run left all eight outcomes unaddressed.

The model bundle leaves S3 unaddressed because it omits C2 and C7. It also describes the VPN (C10) as preventing network access. Under S7, the VPN protects transmitted data after association, while C11 is the control that prevents automatic association.
