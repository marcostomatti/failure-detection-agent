# ML Training Pipeline — Companion Spec (future project)

Status: deferred — separate homelab project with a proper ML stack. The
detection service already produces everything this pipeline needs; **no
on-device changes are required** to start collecting training data.

## Purpose

Turn the frames archived by the detection service into curated datasets and,
eventually, fine-tuned models that outperform the off-the-shelf spaghetti
model on these specific printers, cameras, angles, and filaments — then
compile and roll those models back to the Pi.

## Input contract (produced today by the detection service)

- Archive share layout: `<root>/<printer>/<date>/<job_id>/{frames,triggers}/`
  with one JSON sidecar per JPEG.
- Sidecar schema (versioned): printer, camera, job id, timestamp,
  sample|trigger source, model detections (kind/confidence/bbox), model
  name/version/backend, image dimensions.
- `job.json` per job (end state — finished/canceled/failed) gives weak labels
  for free: frames from jobs that completed cleanly are strong "no failure"
  candidates; trigger frames from confirmed failures are "failure" seeds.

## Pipeline stages

1. **Ingest & dedup:** scan the share incrementally, index sidecars into a
   dataset DB, drop near-duplicate frames (perceptual hash).
2. **Labeling:** open-source tool (e.g., Label Studio) pre-seeded with the
   daemon's own detections as proposals; human review prioritizes trigger
   frames and disagreements.
3. **Dataset curation:** versioned splits (train/val/holdout) with printer/
   camera stratification so evaluation reflects each angle; holdout includes
   full replayed job sequences, not just single frames.
4. **Training:** fine-tune a small YOLO-family model (n/s size) on the curated
   set; runs on homelab GPU or rented compute; experiment tracking kept
   simple (folder-per-run + metrics JSON is enough to start).
5. **Evaluation gate:** must beat the incumbent model on the holdout AND on
   the detection service's `simulate` replay harness (same K-consecutive
   logic, so improvements are measured end-to-end, not just per-frame mAP).
6. **Export & compile:** export `.onnx`; compile `.hef` with the Hailo
   Dataflow Compiler (x86-only toolchain, containerized).
7. **Release:** publish model artifacts (versioned, checksummed) to a fetch
   location; the Pi picks up a new model by config change
   (`inference.model_path` + version bump) — detections and archives are
   already stamped with model version, closing the loop.

## Non-goals

- No online/continual learning on the Pi.
- No automatic label-free retraining; humans stay in the labeling loop.
- No changes to the daemon beyond bumping the configured model artifact.

## Open questions (to resolve when this project starts)

- Where training compute lives (homelab GPU vs rented).
- Whether the dataset DB is the same Postgres instance or its own.
- Retention policy for raw archives once frames are ingested and versioned.
