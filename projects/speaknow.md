# SpeakNow

**Testing a clinic’s AI receptionist over the phone**

I built a voice agent that plays the patient in a test call. I wanted to know whether the appointment on file matched what the caller agreed to. Across **113 test calls**, I documented **16 distinct issues**. Some took more than one call to uncover.

## A booking the caller never confirmed

In one test, the call dropped while the receptionist was offering an appointment. A follow-up call revealed a booking. The first recording alone couldn’t show that the scheduling system had changed.

I used the same approach to check rescheduling and cancellations. I established what was on file, made a request, then called back to check the result. That gave me two kinds of evidence to compare — what the receptionist said and what the next call could retrieve.

## How the test works

1. A Python agent uses LiveKit Agents and a Twilio SIP trunk to place a test call.
2. Deepgram transcribes the receptionist. A language model served by Groq generates the simulated patient’s reply within the scenario, and Deepgram synthesizes the speech.
3. The harness saves a timestamped transcript and separate audio channels for the caller and receptionist. I reviewed those side by side to distinguish a transcription error from an interruption or a missed response.
4. For workflows that change a record, a follow-up call checks the saved result. I grouped reproducible issues by severity.

| Scenario | What I checked |
| --- | --- |
| Scheduling | Did the caller agree to the exact slot before the appointment was booked? |
| Rescheduling | Was the original appointment still available if the caller declined the new time? |
| Cancellation | Could the receptionist handle a request when there was no booking? |
| Refill and handoff | Did the agent collect the request and connect the caller to the right destination? |
| Corrections and interruptions | Did the agent retain corrected information and resume the right step? |

The issue count describes distinct findings. A single issue could appear across several calls. This public summary omits call audio, transcripts, and identifying details.

[Back to my GitHub profile](https://github.com/Vishnu1721) · [See all projects](https://vishnusreeportfolio.netlify.app/#projects)
