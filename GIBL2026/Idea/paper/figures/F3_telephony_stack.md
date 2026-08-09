# F3 — Telephony Stack

**Purpose:** Show how any phone — feature, smartphone, landline — reaches Sahayak through the carrier network, and how codec heterogeneity is normalized before the pipeline sees the audio.

**Caption:** *Figure 4. Telephony stack. Inbound calls from heterogeneous handsets traverse carrier networks using a variety of codecs (G.711, AMR-NB on 2G/3G, Opus on VoLTE/VoIP). The SIP/PSTN gateway terminates the call, decodes and resamples to an 8 kHz mono PCM stream, separates DTMF events, and presents a unified media interface to the Orchestrator. This isolation keeps the upstream pipeline codec-agnostic.*

```mermaid
flowchart TD
  subgraph HANDSETS["Caller Handsets"]
    FP["Feature Phone\n(2G GSM)"]
    SP4G["Smartphone\n(4G VoLTE)"]
    SPAPP["Smartphone\n(VoIP app)"]
    LL["Landline\n(PSTN analog)"]
  end

  subgraph CARRIER["Carrier Network"]
    GSM["GSM / 2G core\n(AMR-NB)"]
    IMS["IMS / VoLTE\n(AMR-WB / EVS)"]
    INET["Internet\n(Opus)"]
    PSTN["PSTN TDM\n(G.711 µ-law)"]
  end

  subgraph GW["SIP/PSTN Gateway"]
    SIP["SIP Trunk\n(carrier-peered)"]
    CODEC["Codec Negotiation\n+ Transcode"]
    RS["Resample to 8 kHz\nmono PCM"]
    DTMF["DTMF Detector\n(RFC 2833)"]
    JITTER["Jitter Buffer\n+ Packet-loss concealment"]
  end

  subgraph UP["Upstream to Orchestrator"]
    FRAME["Unified Frame Stream\n8 kHz mono PCM + metadata"]
    EVENTS["Event Stream\nDTMF, call-state"]
  end

  FP --> GSM
  SP4G --> IMS
  SPAPP --> INET
  LL --> PSTN

  GSM & IMS & INET & PSTN --> SIP
  SIP --> CODEC
  CODEC --> RS
  CODEC --> DTMF
  RS --> JITTER
  JITTER --> FRAME
  DTMF --> EVENTS
```

**Design claims:**
1. 8 kHz PCM is the canonical upstream format — no matter what codec the caller's network used, the pipeline sees the same thing. This is why the ASR is trained on 8 kHz (§6.3); there is no point training on 16 kHz for a production channel that will never deliver it.
2. DTMF is a first-class event stream, not an audio signal. This matters for the PIN-over-DTMF fallback (§7.4): the gateway decodes tones directly rather than asking the ASR to transcribe digit names.
3. The jitter buffer + packet-loss concealment layer is explicit — real telephony is lossy, and the pipeline needs to degrade gracefully (not crash) when frames arrive late or out of order.
4. Transcoding happens once, at the edge. No downstream component deals with codec details.
