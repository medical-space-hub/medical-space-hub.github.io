# Med Space V2 — Workspace upgrade
Upload the archive contents to the repository root on a test branch. Back up main first.

Changes: additive workspace CSS and JS, English LTR document direction, selected static UI translations, section finder (Ctrl/Cmd+K), direct USMLE stage selection, study shortcuts, local resource inbox with URL validation, deduplication and JSON export, flashcard 3D flip and touch swipe, responsive styles and reduced-motion support. Existing routes and medical data retained. The original large inline application remains; this is not a full refactor. Some Arabic strings remain, including dynamically rendered text. The resource inbox is device-local, not a crawler or Supabase importer. No medical content was added.

Validation: original static QA and package validation, new JS syntax check. Browser navigation was blocked by the environment, so visual layout, interactions, authentication, Supabase, external assets and Safari gestures need testing before production deployment. Review the existing GitHub Actions workflow before publishing.
