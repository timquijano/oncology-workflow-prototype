# Oncology Workflow Prototype

A clickable prototype of an AI-assisted, five-stage oncology workflow for a German community practice (Niedergelassene Onkologie).

**Live demo:** https://<your-username>.github.io/oncology-workflow-prototype/

**Deck that informed this:** [available on request]

![Hero screenshot — chevron workflow bar](assets/hero.png)

## What this is

A low-fidelity but clinically-realistic mockup built to think through where AI should sit in the oncology patient journey — not only in the visit note (which is what ambient scribes address), but across the full ~5-week path from referral to treatment.

Five stages, each clickable:

1. **Dokumente** — passive intake of incoming documents (HL7, KIM, fax, post) with auto-extraction and patient mapping
2. **Patientenprofil** — structured profile consolidated from all sources, ready for physician review
3. **Therapieempfehlung** — KI-generated treatment recommendations ranked against S3 / ESMO / NCCN, with comorbidity and interaction checks
4. **Tumorkonferenz** — auto-populated Anmeldebogen for the interdisciplinary tumor board
5. **Kostenübernahme** — pre-drafted Kostenübernahme request for the Krankenkasse

The chevron nav bar at the top is the product's navigation and the product's argument: the oncologist moves forward through the workflow once, and the system carries context across stages rather than forcing the same data to be re-entered three times.

## Why this matters

German oncology community practices handle ~600,000 cancer patients a year across ~360 Niedergelassene practices. The recoverable time in the referral-to-treatment workflow — across all five stages, not only the visit note — is substantial. Most AI products in this space target only the exam-room conversation. The larger opportunity sits in the stages on either side of it.

## How it works

Single-file static HTML. No build step, no dependencies.

- Vanilla JavaScript for stage switching
- CSS custom properties for theming
- IBM Plex Sans / Serif / Mono for typography
- ~34 KB total, loads in <1s

## Running locally

```bash
# Clone
git clone https://github.com/<your-username>/oncology-workflow-prototype.git
cd oncology-workflow-prototype

# Serve (any static server works)
python3 -m http.server 8000
# or
npx serve .

# Open http://localhost:8000
```

## Disclaimer

This is a **non-clinical prototype**. All patient, therapy and trial data are fictional. This mockup does not constitute medical advice and is not a medical device.

## Author

Tim Quijano — [LinkedIn](https://linkedin.com/in/timquijano) · Product Manager focused on AI in regulated healthcare.

## License

MIT — see [LICENSE](LICENSE).
