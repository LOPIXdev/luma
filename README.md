# LUMA — Wearable AI Interface

**Intelligence, within reach.**

LUMA explores a simple idea: what if my personal AI systems were as accessible as speaking, without having to stop working, pick up a phone, or find the right conversation?

I designed LUMA as a wearable access layer for an existing AI ecosystem, using off-the-shelf smart glasses, a smartwatch and a smartphone instead of building custom hardware from scratch. The vision is a natural interface for contextual conversation, instant idea capture and on-demand visual understanding — with the intelligence and context remaining in the systems I already use.

**A physical prototype was tested in October 2026.** The Bluetooth voice path worked with ChatGPT, and the camera-based interaction was explored through the glasses' companion app. The project is now paused as a documented concept and hardware feasibility study, with a clear path for future development when the integration technology matures.

[Vision](#vision) · [Experience](#the-experience) · [Architecture](#architecture) · [Prototype](#physical-prototype) · [Roadmap](#future-roadmap)

---

## Vision

Most AI interactions still begin with a screen. Even a short question can interrupt a workflow: unlock a device, open an application, find the right context, start a conversation and return to the original task.

Each action is small. Repeated throughout the day, those actions become a barrier between an intention and its execution.

LUMA's mission is to reduce that barrier. Rather than introduce another assistant with its own memory, account and interface, LUMA is designed to make an existing personal AI ecosystem more accessible through voice, touch and, where useful, vision.

> **Less friction. More flow.** A wearable should reduce the cost of interacting with intelligence, not create another system that needs to be managed.

## The experience

The intended interaction is deliberately simple: speak a command, reach the correct AI context, communicate naturally and return to the task at hand.

```mermaid
flowchart TD
    A[Speak or trigger a command] --> B[Select the intended AI context]
    B --> C[Conversation or quick capture]
    C --> D[Receive feedback]
    D --> E[Return to the original task]
```

*Conceptual interaction flow — the complete hands-free sequence has not yet been implemented.*

LUMA is intended to complement four existing systems rather than replace them:

| System | Intended wearable experience |
| --- | --- |
| **ENGRAM** | Practise English through natural conversation, receive corrections and explore vocabulary without leaving the current activity. |
| **PACE** | Discuss ideas, resolve questions and work through decisions while studying or developing software. |
| **VERA** | Access the appropriate personal AI context through the same interaction layer. |
| **DropI** | Capture a fleeting thought, a short voice note or a relevant visual and send it to a structured inbox. |

### Example interactions

The following examples illustrate the proposed experience, not a recording of completed features.

> **“Hey LUMA, open ENGRAM.”**  
> The system would resume a predefined learning conversation and initiate a voice session. After a short English practice session, I could end the conversation by voice and continue working.

> **“LUMA, save this to DropI.”**  
> A brief spoken thought would become a note, optionally accompanied by a user-triggered image. An acknowledgement would confirm that the capture was saved.

> **“LUMA, what am I looking at?”**  
> With an appropriately supported camera, an explicit capture would provide visual context to an AI system and return a spoken explanation.

The wearable is not meant to be continuously recording. It should be available when requested and unobtrusive when it is not needed.

<img width="328" alt="IMG_6556" src="https://github.com/user-attachments/assets/b2d36fd3-ebfa-4c91-a5cb-ffc527bc8e03" />


## Architecture

LUMA separates the wearable hardware from the intelligence layer. This is the central architectural decision: the glasses or watch provide input and output; the phone manages connectivity and interaction; existing AI projects and knowledge systems retain their own context.

```mermaid
flowchart TD
    G[Smart glasses] <-->|Bluetooth audio| P[Smartphone]
    P <-->|Native voice session| C[ChatGPT Voice]
    G -.->|Camera and control events| L[Proposed LUMA access layer]
    W[Wear OS watch] -.->|Quick capture| L
    P <-.-> L
    L -.->|Select existing conversation| C
    C -.-> E[ENGRAM / PACE / VERA]
    L -.-> D[DropI / structured capture]
```

*Solid connections represent the voice path tested with the glasses and phone. Dashed connections represent proposed integration paths or contextual routing; they are not implemented LUMA features.*

### Hardware and software responsibilities

| Layer | Role and design direction |
| --- | --- |
| Wearable | Microphone, speaker, optional camera and intentional input controls. Use commercially available hardware. |
| Companion device | iPhone for everyday interaction; Android for experiments and potential companion development. |
| Access layer | A proposed lightweight software component for commands, session control, context selection and capture routing. |
| Intelligence | Existing ChatGPT project conversations, rather than a duplicate model or independent conversation database. |
| Capture | DropI as a separate capture destination; structured storage such as Notion where appropriate. |

The main audio path uses standard Bluetooth. Device controls and media transfer may require manufacturer-supported BLE commands, Wi-Fi or a documented SDK. These capabilities depend on the exact hardware and firmware; they cannot be inferred from a product listing alone.

### ChatGPT-native by design

The initial architecture considered a custom API router, speech processing and a separate context store. As most of my AI workflows moved into ChatGPT Projects, that architecture became less attractive: duplicating conversation context would introduce maintenance, synchronization and additional interaction overhead.

The revised design keeps the native ChatGPT application at the centre. A future access layer should automate only what it can reliably control. Independent APIs remain useful for genuinely external workflows, such as DropI, but are not assumed to provide access to the state of an existing ChatGPT conversation.

## Physical prototype

LUMA was not limited to a concept document. I invested in commercially available wearable hardware, including a camera-equipped pair of smart glasses and a Galaxy Watch8 for the broader wearable workflow. The glasses were selected as an affordable feasibility platform before committing to a premium ecosystem.

The October 2026 experiment used the glasses' standard Bluetooth audio connection with an iPhone, as well as the manufacturer's AIBuds companion application for camera-related exploration.

| Area | Prototype finding |
| --- | --- |
| Voice | Successfully used the glasses' microphone and speakers with ChatGPT Voice on iPhone. |
| Camera | Photo capture and manufacturer-app AI image analysis worked in initial trials. |
| Audio quality | Speech was relatively clear in quiet settings; background noise remained noticeable. |
| Reliability | Unexpected activity while the glasses were switched off, including repeated charging-case behaviour, ended the hardware trial. A return was requested. |
| Smartwatch | Galaxy Watch8 provides a separate Wear OS development and capture platform; a LUMA–DropI watch integration was planned, not demonstrated. |

The experiment established that a wearable can act as a practical voice endpoint for an existing AI assistant. It did **not** establish that the hardware could automatically route commands to a specific ChatGPT project, provide reliable custom camera access or support production use.

The exact underlying OEM board and chipset remained unverified. A custom companion application, firmware and protocol bridge were investigated as possibilities, but not built.

<img width="330" alt="IMG_7460" src="https://github.com/user-attachments/assets/55b45a7c-9dfd-4159-97f7-bea36326dace" />


### What the experiment taught me

The most valuable feature was not the camera, a custom wake word or the number of sensors. It was the ability to talk to an AI system while remaining engaged with the original task.

The most important unresolved problem was therefore not getting sound into ChatGPT. It was reaching the **right existing conversation**, at the right moment, with less effort than opening it manually.

That distinction changed the direction of the project.

## Engineering decisions

LUMA evolved through three architectural approaches:

1. **Hardware-first:** use a camera-equipped OEM device and investigate a custom companion around its available protocols.
2. **Voice-first:** prioritize reliable audio, intentional commands and everyday ergonomics; make visual capture optional rather than a prerequisite.
3. **Context-first:** preserve the existing ChatGPT projects and build only a thin access layer if its benefits justify the implementation and maintenance costs.

The third approach is the retained design. Building another backend to avoid two or three manual actions would contradict the project's mission if that backend required more time and attention than it saved.

Hardware selection follows the same principle. A future device should be chosen for proven reliability, useful input controls, documented interfaces, privacy and everyday comfort — not for the largest claimed camera resolution or the most attractive list of AI features. Mature platforms such as Ray-Ban Meta, or other devices with genuinely supported developer access, are candidates for a future evaluation, not dependencies or confirmed integrations.

## Future roadmap

The project is intentionally paused. The following stages describe how development could resume, rather than work currently in progress.

| Stage | Goal | Status |
| --- | --- | --- |
| 01 — Research and physical feasibility | Explore hardware, test Bluetooth voice and assess the value of wearable interaction. | Initial trial completed |
| 02 — Reliable session control | Open and end a voice session in a predefined ChatGPT project conversation, without touching the phone. | Unresolved |
| 03 — Companion and capture | Add only the necessary command routing and connect quick capture to DropI. | Designed, not built |
| 04 — Visual interaction | Evaluate safe, user-triggered camera capture through documented hardware interfaces. | Future exploration |
| 05 — Everyday validation | Compare the experience with existing manual workflows, including reliability, time saved and maintenance burden. | Not performed |

### The condition for restarting

The decisive test is a complete, repeatable interaction: I can speak a command, open a **specific existing ChatGPT project conversation** in voice mode, talk naturally and end the session without touching the phone.

A reliable, low-maintenance way to achieve that — or a wearable capability that provides a genuinely new practical advantage — would justify revisiting LUMA. Evaluation would include correct context selection, locked-screen behaviour, session termination, failed triggers, recovery steps and the total effort compared with the manual workflow.

<img width="300" alt="IMG_7461" src="https://github.com/user-attachments/assets/217e9358-4966-4173-b882-750ca6179a60" />

## Project status

**Concept archived · Hardware feasibility explored · Development paused**

This repository documents the design and the findings of a physical feasibility experiment. It does not currently contain an installable LUMA application, a custom firmware implementation or a released wearable product. The proposed integrations and illustrated interactions are design targets, not shipping features.

LUMA is a long-term exploration of human–AI interaction. Its success is not measured by the amount of hardware or software it introduces, but by how naturally it fits into the systems and routines that already exist.

**The interface should disappear into the workflow. The intelligence should remain within reach.**
