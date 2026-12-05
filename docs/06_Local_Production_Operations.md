# Local production operations

This operational guide supplements the four governing creative documents. Naming conventions for new production records below are proposed defaults, not claims about existing assets.

## Local access and safety

Root: F:\GITHUB\VENIVIDIVICI. Organon / Local File Access 1.4.8 was confirmed on 2026-12-03 with read and write enabled. In a new conversation discover the local file tools, use list_directory or directory_tree, read_document for text, view_image for reference art, and write_file for text updates. Read existing content before replacing it. For a new file, set an exact destination; for a deliberate replacement, use overwrite explicitly, and verify exact readback. The configured duplicate policy can append a suffix, so always confirm the returned path. Do not assume the cloud working container is the user's F: drive.

Use the local file connection directly when available. Do not use GitHub or Google Drive merely to read/write files already available locally. External research is appropriate for source verification, and missing original source materials may be retrieved with the creator's permission or direction. No passwords, API keys, recovery codes, or authentication tokens in Markdown, JSON or prompts. No commit, push, deploy, publish or upload without explicit permission.

## Workflow A — Research and narration

1. Read START_HERE.md and PROJECT_STATUS.md, the core guides and catalogue. Read previous narration itself and identify the final ongoing action, dates and people.
2. Research actual ancient passages, inscriptions, archaeology and modern scholarship. Record author/work/passage, translation, link, evidence category A–E, uncertainty, source date and relevant claim in a per-episode source register (suggested research/episode-NN-sources.md). Do not mark an unconsulted source as checked.
3. Build a character-led story spine and chronology, with motivated flashbacks and returns. Recording parts are production segments only.
4. Draft one requested section (approximately ten minutes, calibrated against real audio) in plain text, spoken words only. Preserve original imported drafts; use a clearly labelled revision if needed. Store research and correction notes separately.
5. Fact-check dates, architecture, relationships, quotations, source status, anachronisms and transitions. Flag invented incidental viewpoints separately and distinguish uncertain reports from verified facts. Creator review precedes approval.
6. Save approved or draft narration in scripts/episode-NN-section-M.txt using existing numbering. Update catalogue and status only after verifying the file actually exists. Record whether it is drafted, fact-checked, approved or recorded; these are distinct.

## Workflow B — Narration audio

Use ElevenLabs with the established mature, warm, articulate British male documentary voice. Confirm actual voice ID, model, speed, stability and style from approved settings; these have not been verified locally. Do not invent parameters. Keep exact TTS-ready spelling separate from normal historical spelling if necessary; existing drafts use "Domittianne". Confirm pronunciation, pace, loudness and continuity between parts. Measure actual duration and record audio file location and version. Do not overwrite approved masters or spend credits without authorisation. Store any audio edits and production settings outside the spoken text.

## Workflow C — Visuals and editing

Read docs/05_Visual_Art_Style_and_Animation.md and the relevant narration/research. Use the existing nine templates in data/templates.json, especially image, shotlist and animate. Historical prompts in data/prompts.json are provenance, not current assignments. Generate a shot plan in narration order, using unique stable IDs, approximate placement and durations, scene descriptions, prompt, evidence caveats, and reference file paths. Default to batches of ten separate images, not collages; a batch can be smaller if requested. Existing Nerva codes use NV2-###; retain existing codes when recovered. Do not invent or renumber existing IDs.
 
Suggested new visual manifest: research/episode-NN-visual-manifest.md, one row per shot with code, time/passage, prompt, reference(s), output path, version, status and notes. Track approved likenesses for recurring people and architecture using exact file paths; approved references govern identity, not composition. If a necessary reference is missing, report that rather than claiming continuity was checked.
 
Use landscape 16:9 painterly historical reconstructions; aim for 1920x1080 or higher, no embedded captions, watermarks or modern objects. Verify date-specific details and visual continuity. Record generated versus approved separately. Where an image is revised, retain the original unless creator explicitly approves replacing it. Check the actual saved output; do not claim a tool generated or saved a file if it failed. Full-resolution production asset locations have not been established by the audit; avoid mixing them with dashboard thumbnails in assets/images.
 
Animate only where useful, with slow pans, zooms, restrained parallax, atmosphere and soft dissolves; retain painterly appearance. Edit for audio-first listening, consistent loudness and natural pacing. Avoid jump scares, hard cuts and unnecessary spectacle. Record the edit project location, export version, runtime and completion status once known.

## Workflow D — Dashboard and episode tracking

The active site is a static HTML/JSON dashboard. Run from repository root with a local HTTP server (e.g. python -m http.server 8000, then http://localhost:8000/). Do not start a public server or deploy it. Direct file:// opening may fail to fetch JSON.
 
- index.html: home; episode.html?id=NN: dossier; prompts.html: wizard. The active HTML files load assets/pantheon.css, assets/pantheon-header.css and assets/pantheon.js. assets/site.css, site.js and studio.js also exist but are not referenced by those entry pages; preserve them unless a separate migration is approved.
- data/episodes.json: authoritative dashboard catalogue and source links. Keep existing IDs, number, title, subtitle, period, status, statusDetail, summary, brief, context, sections, file paths, source fields and nullable videoUrl. Update the date when changing actual catalogue data. Verify each new relative script path and JSON validity. Do not mark an episode published without a verified episode-specific URL.
- data/templates.json: nine reusable wizard templates — develop, outline, narration, continue, factcheck, image, shotlist, animate, publish. Inspect the current schema before modifying. Preserve field tokens and required fields.
- data/prompts.json: historical archive of 33 entries at audit; not a current work queue. Preserve provenance.
- assets/images/: supplied logos, thumbnail portraits, marble texture, navigation images, Pantheon artwork and overlay frame. These are website/branding assets, not a complete episode asset archive.
- If changing website code, inspect the active dependencies, preserve visual identity, validate JSON and links, and test locally where possible. Do not claim live browser testing without actually performing it.

## Workflow E — Publication preparation (not publication)

Once the creator approves the edit, prepare title, synopsis, description, sources, credits, relevant tags, optional chapters and accurate AI/licensing disclosures in a separate file (suggested research/episode-NN-publication.md). Check current YouTube requirements at that stage. Channel: https://www.youtube.com/@VoicesHistoryLeftBehind. Existing Google Drive folder reference: https://drive.google.com/drive/folders/1LItU6H9aWjAacylHp74X4lIsC6E2fIP6 . These links are retained from project materials, not live-verified in this audit. Actual uploading, publishing and Git operations require explicit approval.

## End-of-session checklist

- Verify each written file by reading back, report exact path and any duplicate/conflict/failure.
- Update PROJECT_STATUS.md with dated progress, verified file locations and the single next actionable task; update data/episodes.json when actual episode progress changes.
- Maintain source and visual records. Do not lose creator corrections in chat history.
- Record anything unfinished or external/unverified. Never infer completion from a generated prompt or a placeholder.
- Leave unchanged assets and approved originals alone. Report any changes to status, scripts or metadata; no automatic publishing.

## Workflow F — Automated episode editing (planned 2026-12-04)
Read [07_Automated_Episode_Production_Plan.md](07_Automated_Episode_Production_Plan.md) for the agreed development and acceptance checklist. Use the existing Organon Local connector and MotoriClip production mode once verified. Supply actual approved script, narration and sequential images; generate an editable draft with alignment flags and five non-repeating randomized camera presets, review and save edits before native local rendering. No CapCut dependency, no paid editing API or generation credits, no silent overwrite, no automated publication. The workflow is not yet implemented; current manual production rules remain in force.
